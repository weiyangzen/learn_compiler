# Research: sources/bpf-next/arch/openrisc/include/asm/syscalls.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/syscalls.h`
- Purpose: prototypes for arch-specific syscall entry wrappers.
- Important symbols: `sys_or1k_atomic`, `__sys_clone`, `__sys_clone3`, `__sys_fork`.
- Dependencies/integration: wrappers are defined in `entry.S`; generic syscalls header is included afterward.
- Risks/study notes: wrapper signatures must exactly match syscall table and register calling convention.
