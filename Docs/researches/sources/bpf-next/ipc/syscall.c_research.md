# Research: sources/bpf-next/ipc/syscall.c

Source group: `group-003896-9f1625317c33`
Grouped report: `Docs/researches/groups/group-003896-9f1625317c33_research.md`

## `sources/bpf-next/ipc/syscall.c`
- Purpose: legacy `sys_ipc` syscall multiplexer for old architectures, plus compat equivalent.
- Important symbols/config: `ksys_ipc`, `SYSCALL_DEFINE6(ipc, ...)`, `compat_ksys_ipc`, `CONFIG_ARCH_WANT_SYS_IPC`, `CONFIG_ARCH_WANT_OLD_COMPAT_IPC`, and version extraction via `call >> 16`.
- Dependencies: dispatches into `ksys_*` helpers from `msg.c`, `sem.c`, and `shm.c`; uses usercopy for embedded arguments like `SEMCTL` and old `MSGRCV` kludges.
- Integration role: ABI compatibility shim only; new architectures are expected to expose direct syscalls instead.
- Risks: argument packing/unpacking is architecture-sensitive and version-sensitive; wrong dispatch or pointer marshalling would break old userspace ABIs rather than core IPC logic.
- Study notes: useful mainly for syscall ABI archaeology; it shows how the underlying helpers are factored so both direct syscalls and multiplexed entrypoints can share implementation.
