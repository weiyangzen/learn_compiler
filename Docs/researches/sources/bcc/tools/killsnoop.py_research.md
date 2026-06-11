# Research: sources/bcc/tools/killsnoop.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/killsnoop.py`
- Purpose: traces `kill()` syscalls, correlating entry arguments with return value and optionally filtering by sender PID, target PID, signal list, or failures only.
- Important symbols/config: `val_t` caches sender PID, target PID, signal, and comm in `infotmp`; `data_t` is emitted on return; filters are text-substituted into the BPF C.
- Dependencies/integration: resolves the actual kernel syscall symbol via `b.get_syscall_fnname("kill")`; uses `printb` for mixed bytes formatting and `/proc/sys/kernel/pid_max` to size columns.
- Risks/study notes: signal filter is expanded as chained `sig != X && sig != Y`; if the syscall entry is missed the return silently drops; only `kill()` is instrumented, not `tgkill`/`tkill`.
