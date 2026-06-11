# Research: sources/bpf-next/tools/perf/builtin-daemon.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/builtin-daemon.c`
- Purpose: implements `perf daemon`, a controller that starts/stops/reconfigures long-lived `perf record` sessions defined in config, with a Unix socket control plane and per-session FIFO control/ack channels.
- Important symbols/config: `struct daemon_session` tracks `name`, `run`, `pid`, `state`, `base`; `struct daemon` tracks config/base paths, sessions, control/output handles, and signalfd; `server_config()` / `session_config()` parse `session-<name>.run` and `daemon.base`; `daemon_session__run()` forks and execs `perf record --control=fifo:control,ack`; `daemon__reconfig()` applies config deltas; `setup_server_socket()` and `send_cmd()` implement client/server command transport; `__cmd_start/signal/stop/ping()` expose subcommands.
- Dependencies: Unix sockets, FIFOs, inotify, signalfd, fork/exec/wait, config loading, fdarray polling helpers, filesystem/path utilities.
- Integration role: orchestration layer for persistent recording services managed through perf config rather than ad hoc shell scripts.
- Risks: heavy global mutable state via `__daemon`; session command execution uses `argv_split()` on a composed shell-like string rather than direct structured argv construction; several kill/wait loops are timeout-based escalation chains; typos in log strings (`ruining session`, `exciting`) suggest less-polished operator-facing paths but not logic issues.
- Study notes: config reload is directory-watch based (`IN_CLOSE_WRITE` on the config file’s directory), not direct file watch, and sessions absent from new config are marked `KILL` then removed.
