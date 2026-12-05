# Changelog

## 1.6.4 (2026-12-05)

- **Fix: read-only jobs and reviews no longer fail at startup.** Since omp 19, omp's `find` tool
  is a semantic code search that is enabled only when the `judge` role resolves to a usable
  model, and omp exits with "Built-in tool unavailable in this session: find" when `--tools`
  names a tool the session lacks. `-a read` jobs and reviews (which run with read access) listed
  `find`, so they failed whenever no judge model was available. Read access now uses
  `read,grep,glob,web_search,todo`, and the worker preamble points at `glob` for listing files.

## 1.6.3 (2026-11-21)

- **The delegate skill loads and answers more reliably.** Measured with NVIDIA SkillEvaluator's
  live A/B runs (Claude Code, 14 cases x 5 attempts, with and without the skill): 99% of
  attempts pass with the skill, 21% without. The fixes it led to:
  - The description starts with "Use when" and names second opinions, cross-model review, the
    `smol`/`slow`/`tiny` roles, "always delegate" and plan-only requests; `when_to_use` adds
    Vietnamese triggers ("delegate cho omp", "giao cho omp smol", ...).
  - Claude passes the model or role the user names verbatim instead of swapping in one it thinks
    is equivalent.
  - On an out-of-scope approval it denies, steers if needed, and never runs the denied command
    itself.
  - `omp-task review --base <branch> -m <role> --detach` is spelled out (`--base` finds the
    merge-base itself).
  - A Troubleshooting table, including how to restart the daemon (`omp-task daemon stop`; the next
    command starts it again).
- **Fix:** `$0.001` in the skill and `/omp:mode` became "<first argument>.001", because Claude
  Code reads `$0` as an argument; it now says USD 0.001.
- `skills/delegate/evals/` holds the 14 eval cases, and a new `skill-checks` workflow runs
  SkillEvaluator's keyless Tier 1 checks (schema, quality, security scan) on every pull request.

## 1.6.2 (2026-11-11)

- **Fewer extra wake turns.** Claude sometimes armed the same `omp-task wait` twice in one turn
  (about 5% of wake turns in recent sessions). Both waits returned on the next wake, so each
  duplicate cost a turn and, in Orca, another status change. The delegate skill and the `then:`
  hint that `wait` prints now say to re-arm once per turn, as the last call, after every reply
  and approve.

## 1.6.1 (2026-11-03)

- **Fix: the `omp:job` relay can hand its result back again.** Claude Code 2.1.3xx gives some
  background agents a `SubagentHandback` tool, and only a call to it delivers the agent's result.
  The 1.6.0 relay guard denied every tool but Bash, so the main thread got "no report was
  delivered" instead of the wait output and kept re-arming without seeing `PENDING:` lines. The
  guard now lets `SubagentHandback` through, the relay is told to use it when it has it, and the
  delegate skill falls back to a foreground `omp-task wait ... --max-wait 1` when a relay result
  carries neither `WAKE:` nor `RELAY-ERROR:`.

## 1.6.0 (2026-11-03)

- **Each job is a row in the agent panel.** Claude now waits on a job through the plugin's new
  `omp:job` agent (`agents/job.md`, haiku, Bash only), started in the background with the
  description `omp <short id>: <title> [<model>]`, or one per group (`omp group <name>: ...`).
  The agent loops on `omp-task wait --max-wait 540` and, when the job needs Claude or ends,
  returns the wait output verbatim; it never answers or approves anything. Claude Code and Orca
  show the job as an agent row, `claude -p` and the SDK get the output as the agent's task
  notification. After answering or approving, Claude re-arms the same agent with SendMessage:
  it resumes in the background as the same row and wakes Claude the same way. A new agent is
  started only when that fails or after 20 re-arms (each round adds about 1k tokens to the
  agent's context). The first relay costs about 8k haiku tokens (about $0.001), a re-arm
  $0.0004 to $0.0008.
- **Long jobs in `claude -p` and the SDK**: background agents still running 10 minutes after
  Claude's last turn are stopped there unless `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0`; in `bash`
  mode the skill now gives the background `wait` the largest Bash `timeout` allowed (10 minutes
  by default in `-p`) and re-arms it when stopped. Both are documented in the README.
- **Status line for those rows** (Claude Code TUI): the plugin's `settings.json` sets
  `subagentStatusLine` to the hidden `omp-task statusline`, which replaces an omp row's text with
  the job's state, elapsed time, model, cost and what it waits on (`needs: approval bash: make
  test`, `held for user: ...`, a group's counts). Other agents' rows are left as Claude Code
  draws them; it never starts the daemon and gives up after 3 s. Plugin settings get no
  `${CLAUDE_PLUGIN_ROOT}`, so the SessionStart hook writes `<state dir>/subagent-statusline`
  pointing at the plugin. A `subagentStatusLine` of your own takes precedence.
- **`supervise` setting and `/omp:mode [subagent|bash]`** (`omp-task mode`): `subagent` is the
  default; `bash` brings back the background Bash `wait` of 1.5. `run`/`continue`/`review`/
  `resume --detach` and `plan apply` now end with `next:` lines for the configured mode (with the
  agent's exact description and prompt), and `--json` detached starts carry `supervise` and, for
  `subagent`, `agent: {description, prompt}`. Without the Agent tool or background agents, the
  skill falls back to the Bash wait.
- **The relay can only wait.** A new PreToolUse hook (`omp-task hook relay-guard`) denies every
  call of the `omp:job` agent other than `omp-task wait` with plain arguments, so text from the
  worker cannot make it approve, reply or run anything; when the guard itself cannot run, the
  call is refused. Other calls skip the hook's Bun start (a shell check for `omp:job` comes
  first). The skill reads a request in `omp-task status` before
  approving it from a relay wake.
- Notices in `wait` output say how to re-arm for the configured mode (SendMessage to the relay,
  or the background Bash command). `resume --detach` asks to re-arm the existing relay, and
  start one only if there is none.
- `--json` detached starts carry `wait_scope` (`job` or `group`) and `wait` (the command);
  `plan apply --json` now carries `supervise`, `wait_scope`, `wait` and `agent` too.
- `omp-task mode` replaces a wrong `supervise` value instead of refusing the file.
- `OMP_TASK_HOME` must be absolute or start with `~/` (a relative one is refused), and a relative
  `XDG_STATE_HOME` is ignored; the status line's shell line in `settings.json` follows the same
  rules, `~/` included.
- The status line validates each row on its own, leaves finished relays' rows alone, and cuts
  rows by display width (CJK, emoji). A `-g` job's `next:`
  line asks for one wait for the whole group once all of its jobs are started.

## 1.5.0 (2026-11-03)

Removes the Claude Code UI of 1.4 (the hooks module): read the first item before upgrading.

- **No more omp UI of its own.** The band above the prompt, the `/omp-jobs` pane, toasts, the
  `mcp__omp__ask_user` tool and its dialogs, `/omp-mode` and the `ui` config block are gone,
  with the hidden commands behind them (`ui-state`, `ui-feed`, `await-ref`, `ui-mode`) and
  `reply`/`approve --by user`/`--quiet`. Hosts that run Claude Code from outside (Orca, Claude
  Desktop) never saw that UI. They track a session through Claude Code's hooks and flag it as
  waiting on you only for a permission prompt, an elicitation or Claude's own question dialog.
  An `ask_user` call therefore made a session look busy while it sat blocked on you, for up to
  the request's 20 minutes, and held up Claude's handling of every other job meanwhile. A `ui`
  block left in the config is ignored. Claude Code 2.1.91+ is enough again.
- **`omp-task hold JOB --ref REF [--for 2h]`**: Claude puts a worker's question or approval to
  you. `wait` no longer wakes for that item or shows it as `PENDING:`, and the item expires
  after `--for` (default 2h) instead of the answer/approval timeout. While every open item of a
  job is held, the job's `--timeout` clock stops, so a slow answer does not get the job killed.
  `status` shows the item as `HELD`, and `status --json`/`wait --json` give `held_until`. Answer
  it later with `reply`/`approve --ref` as usual. A hold does not survive a daemon restart.
- The skill puts a request that is yours to you through the host's own means. It uses Claude's
  question dialog (with the worker's options as written) when no other job is running, and
  otherwise asks in its reply and ends the turn, so the other jobs keep waking it.
- First answer wins, `--ref` when a job has several open items, and `RESOLVED:` for items a
  rule or a timeout settled all work as before. The job database stays `omp-task/3`.

## 1.4.2 (2026-11-02)

- **Concurrency is limited per Claude session, not across all of them.** The new
  `max_concurrent_per_session` (default 4) caps the jobs one Claude Code session runs at once;
  jobs started outside Claude Code share one allowance. The global `max_concurrent` no longer
  defaults to 4: it applies only when set. A queued job's `queued:` line names the limit.

## 1.4.1 (2026-11-02)

- **Read-only shell commands no longer wake Claude when omp asks before it starts the call.**
  omp 18.14 sends a bash approval and the call's start in either order; when the approval came
  first, the daemon did not know the call's working directory and asked Claude even for
  `cat`, `ls` or `grep`. A bash approval now waits up to a second for its call's start.
- **A checkpoint wakes `wait` once, not twice.** `wait` holds a checkpoint for up to a minute,
  so a question, a stall or an interruption that follows wakes Claude once with both, and a job
  that ends meanwhile wakes it only for the end (the report has the rest). Each wake is a Claude
  turn, and each turn a notification in Claude Code or Orca.
- Workers are told to keep progress, results and passing checks to plain notes and to set
  `checkpoint` only when the brief asks for one or before they depart from the brief.

## 1.4.0 (2026-10-31)

- **omp jobs in Claude Code's UI** (requires Claude Code 2.1.316+). The plugin now ships a
  hooks module (`hooks/register.tsx`): a band above the prompt with the session's jobs, cost and
  open requests; an `/omp-jobs` pane with each job's status, latest activity, `[Review]`,
  `[Cancel]` and `[Details]`; toasts when jobs end and notifications when one fails or needs
  you. Only the current session's jobs are shown.
- **Questions and approvals that are the user's.** Claude calls the new `mcp__omp__ask_user`
  tool with the job and ref of a `PENDING:` line. A question with 2-4 options opens Claude
  Code's question dialog, any other question and every approval a dialog pane (allow once, this
  exact command, a rule, the tool for the session, deny, deny with a message). What reaches the
  worker is one of its own options, verbatim, or what the user typed; an answer the dialog gave
  while the user was away is never sent.
- **Who decides**: `ui.decider` in the config (`claude` by default, `both`, `user`) and
  `/omp-mode` for the current session. In `user` mode `wait` does not wake Claude for
  questions and approvals while the session's UI is connected, and hands them over as soon as
  it is not.
- **First answer wins.** The daemon records who settled each request (`claude`, `user`, a
  rule, expiry, the job's end). A `reply`/`approve` that comes second exits 2 with `already
  decided|answered by the user at HH:MM (...)`, also after the job has ended; `wait` prints a
  `RESOLVED:` line once for a request it showed that someone else settled.
- `reply`/`approve` need `--ref` when the job has several open requests of that kind (exit 2
  with the list).
- New config block `ui` (`decider`, `notify`, `band`, `recent`), hidden CLI commands for the UI
  (`ui-state`, `ui-feed`, `await-ref`, `ui-mode`) and a `--by user` that needs the UI stream's
  token. The database moves to `omp-task/3` (upgraded in place).
- `/omp-jobs` and `/omp-mode` run even while Claude's turn is busy (an `ask_user` waiting on
  you). Closing the dialog pane returns `dismissed` to Claude within seconds. The UI shows jobs
  by the random tail of their id (`9e09`), and approvals by their command without omp's
  `Command:` label (the suggested rule too). Headless sessions (`claude -p`, the SDK) open no UI
  stream, so the `user` mode never hides requests from a Claude that is alone.
- `wait --json` lists the requests someone else settled in each job's object (`resolved`).

## 1.3.2 (2026-10-30)

- A job's `events.jsonl` no longer grows with the square of a reply's length: by default
  (`event_log: "compact"`) streamed `message_update` frames are logged without the full message
  so far, which omp repeats twice in each of them; the deltas and `message_end` still carry the
  text. Long jobs went from hundreds of megabytes (up to 4 GB) to a few megabytes.
  `event_log: "full"` keeps every frame as before, `"off"` writes no event log.

## 1.3.1 (2026-10-29)

- Opening the job database waits for another process that holds a lock on it (a daemon that is
  starting up or recovering after a crash) instead of failing with "database is locked": the
  busy timeout is now set before the switch to WAL mode.

## 1.3.0 (2026-10-29)

- Read-only shell commands no longer wake the orchestrator (`builtin:read-only`, `edit` access):
  `ls`, `cat`, `head`, `tail`, `wc`, `grep`, `rg`, `find`, `sort`, `uniq`, `sed -n 'N,Mp'`,
  `cd` and a few more, joined by `&&`, `||`, `;` or `|`, with `2>/dev/null`-style redirects,
  are approved by themselves when their words are plain (no variables, unquoted globs or `~`),
  paths stay inside the job's directories, and the bash call sets no environment variables.
  Arguments that write, run a program or never end (`find -exec`/`-delete`, `sort -o`,
  `uniq IN OUT`, `rg --pre`, `tail -f`) still ask, and so does `git`, which repository
  configuration can make run a helper. The job report counts these "shell reads
  auto-approved". `--no-read-only` (or `--deny builtin:read-only`) turns it off.
- `approve --same` approves a request and allows that exact command for the rest of the job;
  `approve --rule GLOB` adds an allow rule, which must approve the request. Both carry over to
  `continue`, and decide other open approvals the rule covers.
- Allow rules now cover pipes: a command line is split at `|` too and every command must match
  (`bun test*` with `tail` approved covers `bun test 2>&1 | tail -50`; `bun test | sh` still
  asks). `2>/dev/null`, `>/dev/null`, `&>/dev/null` and `2>&1` no longer block a rule;
  parentheses and other redirects still do. Quoted text such as `grep '<div'` no longer counts
  as a redirect. In rules, `\*`, `\?` and `\\` match those characters.
- No allow rule approves a command omp shortened in its approval prompt (over 2000 characters),
  since the hidden part could be anything.

## 1.2.2 (2026-10-29)

- Workers read and search with their tools, not the shell: the worker preamble names the tools
  (`read`, `grep`, `find`, `glob`) and says a read written as a command in the brief, AGENTS.md
  or docs (`ls`, `cat`, `grep`, `sed -n`, `node -p "require(…)"`, …) is still done with the
  matching tool. The brief template and the skill no longer let a brief list read commands
  under "Allowed commands" or `--allow`, and write search checks in "Done when" as "no matches
  for X in Y (grep tool)" instead of a `grep -rn` command.

## 1.2.1 (2026-10-29)

- Downgrade guard: a job database of a newer layout is refused instead of reset (which dropped
  the newer build's job records), and the CLI no longer replaces a daemon that runs a newer
  version; both say to update omp-task (`/reload-plugins` in Claude Code). omp-task 1.1.x and
  older have neither guard: update every open Claude Code session before it runs `omp-task`
  against a 1.2 daemon.

## 1.2.0 (2026-10-29)

- Workers no longer carry the identity of the Claude Code session that happened to start the
  daemon. The daemon drops session and terminal-pane variables (`CLAUDE_CODE_*`, `CLAUDECODE`,
  `OMP_TASK_CLAUDE_SESSION`, `ORCA_*`, `TMUX_PANE`, …), and each worker gets only its own job's
  `OMP_TASK_CLAUDE_SESSION`. Before, every worker reported to, and could reach, the first
  session's pane and messaging socket.
- A job reports `other_changes`: changed files its edit/write tools never named, made by its
  shell commands or by someone else in the same checkout (the user, another session). The
  skill says not to revert or delete them without checking. The database is upgraded in place
  (a new column); job records are kept.
- `wait --group` waits only for the calling Claude session's jobs (and jobs of no session);
  starting a job in a group that has unfinished jobs of another session prints a warning, and
  `summary` marks them `[another session]`.
- A queued job says what holds it back (`queued:` in `run --detach` and `status`,
  `queue_reason` in JSON), naming the job that holds the checkout and whether it belongs to
  another Claude session.

## 1.1.2 (2026-10-29)

- An interrupted job keeps its concurrency and writer slot until it is resumed or cancelled.
  Before, restarting the daemon let a queued job take the slot, and `resume` then ran both, so
  two jobs could edit one checkout at once.

## 1.1.1 (2026-10-29)

- Approval rules split a command list joined with `&&`, `||` or `;` (outside quotes) and
  approve it when every command matches an allow rule, so `mkdir -p x && cp a x/` with a rule
  for each no longer wakes you; a deny rule matching any command denies the list. Pipes, `&`,
  redirects and substitutions still always ask.
- The bash no-ops `true` and `:` are approved without a rule, and the worker preamble tells the
  worker not to run placeholder commands or chain with pipes and redirects.
- A checkpoint keeps up to 4000 characters (was 300), so `wait` prints the worker's whole
  summary instead of cutting it mid-word.

## 1.1.0 (2026-10-29)

Drops compatibility with omp-task 0.2 and with earlier builds, and changes some CLI behaviour
(the `wait` exit code, removed flags, a job database reset): read the first items before
upgrading scripts.

- `wait` (and `run`/`continue`/`review` without `--detach`) exits 0 when a job needs you, not
  4: read the last line, `WAKE: <job> <reason>` or `WAKE: done (...)`. A background wait no
  longer shows as failed in Claude Code.
- A wake prints a one-line `PENDING:` summary per open question or approval just above `WAKE:`,
  so a long approval (an `eval` script) does not bury what is needed.
- `status --group G` is the same as `summary G`.
- `watch --last N` prints a job's last N events and exits, also while it runs; the stalled-job
  hint uses it instead of a `watch | tail` that waited for the job to end.
- `--carry-dirty`: the carried changes are committed on the job's branch as its base, so
  `diff`, `apply` and `review --job` show only the worker's changes (before, `apply` failed
  because the patch also contained the user's own uncommitted changes).
- `continue` keeps a disabled timeout (`--timeout 0`), `--add-dir` and `--omp-args` of its
  parent.
- A read-access job reports no changed files (anything that changed was someone else's edit).
- Plan files reject unknown keys in `defaults` and tasks instead of ignoring them.
- Job blocks show the job's files directory; `PENDING:` lines carry the ref; the wake hints
  say `resume --detach` and "re-run the same wait"; `--help` lists the flags it was missing.
- omp 18.12 or later is required: a worker that cannot negotiate RPC protocol v2 fails at once
  with "update omp", the grace timer for an omp that never sends `prompt_result` is gone, and
  `doctor` flags an older omp.
- The job database has a single v1 layout. A database from an earlier build is reset on the
  daemon's first start (job records are dropped; job files and worktrees stay on disk).
- Removed: importing omp-task 0.2 jobs, the `--interval` flag of `wait`/`watch`, and the
  installer's removal of the old `omp-delegate` plugin.
- Fewer approval wake-ups: the brief template has an "Allowed commands" section, the skill asks
  for a matching `--allow`, and the worker preamble prefers read/search tools for checks the
  brief does not list.
- Skill and docs: `approve --session` allows only that tool for the rest of the job;
  `tool:<name>` allow rules skip the chaining check; `--isolate auto` needs a git repository
  with a commit; plan files and `--3way` are described precisely. The README is rewritten, with
  a Vietnamese translation (`README.vi.md`).

## 1.0.0 (2026-10-28)

A rewrite in TypeScript on Bun around a per-user daemon. Highlights: Claude is woken only when it is needed, git worktree isolation, dependencies, groups and budgets, structured reviews, the `omp` plugin with hooks, and release binaries. Built in milestones:

### M7: hardening and release

- Release binaries: `bun run build` compiles self-contained `omp-task` binaries for linux and
  macOS (x64, arm64) with `SHA256SUMS`; pushing a `v*` tag checks the version, runs the checks,
  builds and publishes a GitHub release. Prompts and the example config are built in, and the
  binary starts its daemon from itself. The whole e2e suite runs against a binary with
  `OMP_TASK_TEST_BIN=<binary> bun test`.
- `omp-task install-binary` (plugin launcher) downloads this version's binary, checks its
  sha256 and uses it from then on, so Bun becomes optional; a binary from another version is
  ignored.
- Jobs of omp-task 0.2 in the same state dir are imported on the daemon's first start (numbers,
  report and feed); unfinished ones become `failed`, finished ones can be `continue`d.
- Retention: finished jobs and their files are deleted after `job_retention` (default 30d; jobs
  that still own a worktree are kept), daily and at daemon start; `prune --jobs [--older D]
  [--dry-run]` does it by hand. Durations accept days (`7d`).
- `bun run contract`: opt-in contract tests against a real omp and model (completion, continue,
  question, approval and allow rule, checkpoint, review, cancel).

### M6: plugin layer

- The plugin is now called **`omp`** (was `omp-delegate`): `/omp:delegate`, `/omp:review`,
  `/omp:adversarial-review`, `/omp:status`, `/omp:result`, `/omp:cancel`, `/omp:transfer`,
  `/omp:setup`. Uninstall `omp-delegate@omp-tools` when upgrading.
- `bin/omp-task` puts the v1 CLI on Claude's PATH (Claude Code 2.1.91+). It runs on Bun and
  installs its runtime dependency on first use. The v0.2 Python CLI and its tests are gone;
  Python is no longer needed.
- Hooks: SessionStart tags jobs with the Claude session id (`claude_session` in `--json`);
  SessionEnd cancels the session's jobs when `on_session_end` is `cancel` (default `keep`); the
  opt-in Stop gate (`stop_gate` in the config, `omp-task setup --stop-gate on`) reviews the
  uncommitted changes with a cheap model when Claude finishes a turn and blocks the stop on
  findings at `min_severity` (default high) or above. It reviews each state of the tree once,
  at most `max_per_session` times, and never when a stop hook is already active.
- `omp-task setup [--stop-gate on|off]` creates the config from the example and toggles the
  gate; `omp-task hook <name>` runs a hook; `doctor` shows the gate and the Claude session.
- The `delegate` skill is rewritten for v1 around one rule: start detached, `wait` in the
  background, end the turn. New reference `fan-out.md` for groups, dependencies and plan files.
- `install.sh` installs with Bun and removes the old plugin; CI drops the Python job.

### M5: structured review

- `omp-task review` runs a read-only job that must hand in its review through the
  `submit_review` host tool: a verdict (`approve`, `approve_with_comments`, `request_changes`), a
  summary, and findings with severity, file, line, title, detail, suggestion and confidence. The
  payload is checked against a zod schema; an invalid one goes back to the worker with the fields
  to fix (twice at most), and a worker that never hands in a valid review fails the job.
- Targets: uncommitted changes including untracked files (default), `--staged`, `--base <ref>`
  (since the merge-base, uncommitted changes included), `--commit <sha>`, and `--job <id>` for a
  worktree job's changes before `apply`. `--adversarial` switches to a prompt that tries to break
  the change; `--focus` says what to look at hardest. Model, preset, timeout, group and budget
  work as for `run`.
- The diff is saved as `review.diff` in the job directory and pasted into the prompt when under
  150 KB; larger diffs are referenced with the list of files.
- `result`/`wait` print the review as markdown (never cut short); `--json` adds `review` (the
  validated object) and `review_of` (mode, target, focus).
- Backends can now offer extra host tools per session.

### M4: scheduler, dependencies, budgets, and waking the orchestrator less

- Attention: the orchestrator is woken only when it has something to do. `wait` returns (exit 4)
  for a question, an approval, an interrupted job, a **checkpoint** (the worker calls
  `notify_orchestrator` with `checkpoint: true`; plain progress notes never wake) or a
  **stalled** worker (no activity for `--stall-timeout`, default 10m; five failing tool calls in a
  row; or the same call failing three times). Notices are delivered once. The last output line
  says why: `WAKE: <job> checkpoint` or `WAKE: done (3 completed, 1 skipped)`. A finished job's
  report is cut to 40 lines there (`result --full` has it all). `wait --no-checkpoint` ignores
  checkpoints.
- `watch` piped (Monitor, scripts) prints only lines that need the orchestrator (questions,
  approvals, checkpoints, stalls, errors, the end); `--verbose` prints everything. `run --detach`
  no longer suggests a Monitor feed, only a background `wait`.
- Approval rules: `--allow GLOB` / `--deny GLOB` (repeatable, also `allow`/`deny` in config
  defaults and presets; they add up) decide matching approvals without asking. `tool:<name>`
  matches a whole tool. Deny wins; an allow rule never matches a command that chains, pipes or
  redirects. Decisions show in the feed as `AUTO-APPROVE`/`AUTO-DENY`.
- Dependencies: `--after <job>[,<job>]` keeps a job `blocked` until they end; it is `skipped` if
  one did not complete (down the whole chain), unless `--after-any-outcome`.
  `{{result:<job>}}` in a prompt is replaced by that job's report when the job starts.
- Groups: `-g/--group NAME`, `wait --group`, `list --group`, `summary <group>`.
- Concurrency: `max_concurrent` (default 4), per group (`groups.<name>.max_concurrent` or the
  plan), and `max_writers_per_repo` (default 1) for jobs that edit a checkout without a worktree.
  Waiting jobs are `queued`. `cancel` works on blocked and queued jobs.
- Budgets: `--budget USD` (or `budget` in a preset) stops a job as `over_budget`;
  `groups.<name>.budget_usd` and `daily_budget_usd` stop running jobs and keep new ones from
  starting.
- `plan apply <file.yaml|json> [--dry-run]`: a group of tasks with `after`, defaults, briefs
  relative to the plan file and `{{result:<task>}}`; checked for unknown names and cycles before
  anything is created.
- Limits come from the user config and plan files only; a repository cannot raise them.

### M3: worktree isolation

- `--isolate auto|worktree|none` on `run` (also an `isolate` config setting). `auto`, the default,
  runs `--access full` jobs in a git worktree of the repo when it has a commit; other jobs keep
  running in the checkout. Worktrees live under the state dir on branch `omp/<job id>`;
  `--carry-dirty` copies the checkout's uncommitted changes into it. `continue` keeps working in
  the parent's worktree. Changed files are reported relative to the worktree.
- New commands: `diff <job> [--stat]`, `apply <job> [--3way] [--keep]` (checks first, so a patch
  that does not apply changes nothing; with `--3way` conflicts are left as markers and named),
  `discard <job>`, `prune [--older 7d] [--dry-run]`. Text and `--json` output show the worktree.
- Implemented by an omp worker (`smol`) from a written brief, reviewed and adjusted here.

### M2: per-user daemon

- A daemon now owns the job database and runs every job. The CLI talks to it over HTTP on a
  unix socket (one daemon per state dir) and starts it on demand; concurrent CLIs on a cold start
  still end up with exactly one daemon (`O_EXCL` lock file plus pid check).
- `wait` long-polls and `watch` streams server-sent events, so neither polls the database.
- Crash recovery: jobs the daemon was running when it died or was stopped become `interrupted`.
  `omp-task resume <job>` continues the job in its omp session under the same job id (omp's
  `--restore` does not work in RPC mode); if omp had not saved the session yet, the job starts
  over. With `"auto_resume": true` in the config the daemon resumes them by itself. `wait`
  returns exit 4 for an interrupted job; `cancel` gives it up.
- omp keeps working on its turn after its stdin closes, so on recovery the daemon stops a worker
  that outlived its daemon before anyone resumes the session.
- Cost, tokens and tool counts are saved as they change, so an interruption loses none of them.
- The daemon stops after 15 minutes with no jobs and no clients (`daemon_idle_timeout`), and
  restarts by itself when idle and the CLI is a different version.
- New commands: `resume`, `daemon` (foreground), `daemon status`, `daemon stop [--force]`.
  `doctor` shows the daemon. New exit code 5: the daemon could not be started or reached.

### M1: core and omp-rpc backend

- `src/cli/main.ts`: the v1 `omp-task` CLI with every v0.2 command (`run`, `continue`, `wait`,
  `watch`, `steer`, `reply`, `approve`, `cancel`, `status`, `result`, `list`, `doctor`), the same
  flags, exit codes, text output and `--json` keys. Run it with `bun src/cli/main.ts`.
- Job state lives in SQLite (`state.db` in the state dir, WAL). Control commands are queued in
  the database and picked up by the job's runner, so no per-job socket is needed.
- `JobRunner` (`src/core/runner.ts`) drives one job; the omp-rpc backend is split into a pure
  protocol state machine (replayed against the M0 fixtures in tests) and a process wrapper.
- Behaviour changes from v0.2, all from the M0 recordings:
  - jobs end on omp's `prompt_result`, so long histories elided from `agent_end` no longer
    matter;
  - protocol v2 is negotiated, so frames over 1 MB arrive whole instead of truncated;
  - a brief over 900 KB is handed to omp as a file (omp rejects longer input lines);
  - job cost includes subagents (`get_session_stats` leaves them out);
  - a final message with `stopReason: "error"` fails the job.
- Tests: a TypeScript fake omp that speaks the recorded protocol, the v0.2 end-to-end suite
  ported to `bun test`, plus unit tests for the core.

### M0: spike + scaffold

- Start of v1: a TypeScript/Bun rewrite with a per-user daemon.
- Bun project scaffold: `package.json` (pinned deps), strict `tsconfig.json`, Biome, CI workflow
  (`bun test`, typecheck, lint, the v0.2 Python tests, `claude plugin validate --strict`).
- `src/backends/omp-rpc/framing.ts`: JSONL splitting and protocol-v2 `rpc_chunk` reassembly.
- RPC recorder (`bun run record`) and 10 recorded omp 18.12 RPC fixtures in `tests/fixtures/rpc/`,
  with invariant tests.
- Probes: `scripts/probes/omp-flags.ts` (which session flags work in RPC mode),
  `scripts/probes/unix-serve.ts` (HTTP/SSE over a unix socket with Bun).
- The v0.2 Python CLI and plugin are unchanged.

## 0.2.1 — 2026-10-27

- Fix: long jobs were reported as FAILED ("supervisor exited without recording a result")
  because the supervisor crashed on the string marker omp inserts when it elides
  `agent_end` history.

## 0.2.0 — 2026-10-25

- Jobs now run under a detached supervisor that drives `omp --mode rpc` instead of `omp -p`.
- New `ask_orchestrator` / `notify_orchestrator` host tools: the worker can ask a question and
  wait for the answer, or post progress notes.
- `edit` access forwards shell/eval approval requests to the orchestrator
  (`omp-task approve [--session|--deny]`) instead of silently denying them.
- New commands: `steer`, `reply`, `approve`, `watch` (one line per event, for Claude's Monitor).
- `wait` (and `run` without `--detach`) return with exit 4 as soon as a job needs an answer or
  approval; unanswered items expire (`--answer-timeout`, `--approval-timeout`).
- `--timeout` is enforced by the supervisor with an RPC abort.
- Skill workflow: start detached, background `wait` to be woken, no polling loops.

## 0.1.0 — 2026-10-25

- `delegate` skill: brief → run → review → continue workflow for Claude as orchestrator.
- `omp-task` CLI: run / continue / status / wait / result / list / cancel / doctor, job records,
  changed-file detection, presets, read/edit/full access levels.
- `install.sh` with plugin, dev-link and CLI-only modes.
