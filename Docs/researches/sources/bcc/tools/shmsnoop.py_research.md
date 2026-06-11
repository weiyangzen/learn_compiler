# Research: sources/bcc/tools/shmsnoop.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/shmsnoop.py`
- Purpose: traces SysV shared-memory syscalls (`shmget`, `shmat`, `shmdt`, `shmctl`) with entry arguments captured in eBPF and return values emitted on kretprobe.
- Important symbols: `val_t` carries syscall-specific args plus `id/ts/ret/comm`; `infotmp` caches entry state by `pid_tgid`; `events` is the perf buffer; Python decoders `shmflg_str()`, `shmctl_cmd()`, `sys_name()`.
- Dependencies/config: BCC `BPF`/`ArgString`, kernel syscall symbol resolution via `get_syscall_fnname()` and `ksymname()`, optional PID/TID/name/duration/timestamp filters.
- Integration role: userland builds C text with inline `FILTER`, attaches each syscall only if the symbol exists, then formats syscall-specific argument output.
- Risks/study notes: relies on kprobe-able syscall entrypoints and manual flag tables; name filter is post-capture in Python; no lost-event handling beyond map miss checks.
