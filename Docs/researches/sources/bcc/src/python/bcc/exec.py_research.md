# Research: sources/bcc/src/python/bcc/exec.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/exec.py`
- Purpose: tiny fork/exec coordination helper with deferred child startup and SIGCHLD-based exit tracking.
- Important symbols/configuration: global `pipe_read`/`pipe_write`; `run_cmd(args)` forks and blocks child on pipe read before `execvp`; `cmd_ready()` releases the child; `cmd_exited()` reports global `child_exit`.
- Dependencies: standard `os`, `signal`, `sys`.
- Integration role: provides a controlled way to start a traced target only after the parent has finished setup, likely for tests/tools that need probes attached before workload execution.
- Risks: global single pipe and single `child_exit` flag make concurrent/multi-child use unsafe; `run_cmd()` installs a process-wide `SIGCHLD` handler each call; child `finally` block calls `sys.exit(0)` even after failed `execvp` handling, which is redundant and easy to misread.
- Study notes: the child closes the write end and blocks on one-byte read, so parent sequencing matters; `_child_signal_handler` reaps all exited children with `waitpid(-1, WNOHANG)`.
