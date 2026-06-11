# Research: sources/bpf-next/kernel/entry/syscall_user_dispatch.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/entry/syscall_user_dispatch.c`
- Purpose: implements syscall user dispatch filtering and ptrace/prctl configuration.
- Important symbols/config: fast path `syscall_user_dispatch()`, signal helper `trigger_sigsys()`, config setters/getters `set_syscall_user_dispatch()`, `syscall_user_dispatch_get_config()`, `syscall_user_dispatch_set_config()`.
- Dependencies/integration: uses `current->syscall_dispatch`, architecture helpers like `arch_syscall_is_vdso_sigreturn()`, syscall rollback, `access_ok()`, tagged-address handling via `untagged_addr()`, and signal delivery (`SIGSYS`, `SIGSEGV`).
- Risks/study notes: inclusive mode is implemented by range inversion (`offset = offset + len; len = -len`), so reading the dispatch predicate requires care; selector faults terminate the task; configuration ABI is size-sensitive through `struct ptrace_sud_config`.
