# Research: sources/bpf-next/kernel/futex/syscalls.c

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/futex/syscalls.c`
- Purpose: syscall-facing futex ABI layer for classic futex, futex2-style calls, robust-list syscalls, timeout parsing, and command dispatch.
- Important symbols/config: robust-list syscalls (`set_robust_list`, `get_robust_list`, compat variants), central dispatcher `do_futex()`, timeout helpers `futex_cmd_has_timeout()` and `futex_init_timeout()`, legacy `futex` / `futex_time32`, futex2 parsing `futex_parse_waitv()`, futex2 timeout setup, and futex2 syscalls `futex_waitv`, `futex_wake`, `futex_wait`, `futex_requeue`.
- Dependencies: futex core helpers, time namespace conversion (`timens_ktime_to_host`), compat support, ptrace permission checks for robust-list access, and `futex_wait`/`wake`/`requeue`/PI implementations from other futex files.
- Integration role: this file translates user ABI into internal flags/structures and routes to the correct implementation. It is also the visible boundary between old futex ops and futex2-style vectorized/wider interfaces.
- Risks: ABI validation is strict and easy to break: timeout semantics differ by command, futex2 flags must be sanitized, and robust-list access is permission-checked under `exec_update_lock`. The legacy `do_futex()` path also overloads arguments in historically awkward ways.
- Study notes: use `do_futex()` as the opcode map for legacy behavior, then read `futex_parse_waitv()` and the futex2 syscalls for the newer API surface.
