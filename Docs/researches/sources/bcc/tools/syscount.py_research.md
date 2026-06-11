# Research: sources/bcc/tools/syscount.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/syscount.py`
- Purpose: summarizes syscall counts or cumulative latencies, optionally filtered by pid/tid/ppid/failure/errno/syscall, and can also execute a command then trace it.
- Important symbols: BPF `data` map keyed by syscall id or pid; optional `start` map for latency mode; Python helpers `handle_errno()`, `print_count_stats()`, `print_latency_stats()`, `agg_colval()`.
- Dependencies/config: tracepoints `raw_syscalls:sys_enter/sys_exit`; BCC helpers `run_cmd`, `cmd_ready`, `cmd_exited`; syscall name tables from `bcc.syscall`.
- Integration role: one of the more central generic observability tools, serving both top-like summaries and targeted command tracing.
- Risks/study notes: in latency mode `start` entries are looked up but never deleted on exit, so stale TID keys can accumulate over time; `--exec` and `-p` are intentionally mutually exclusive because exec injects its own PID filter.
