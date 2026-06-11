# Research: sources/bpf-next/arch/openrisc/kernel/sys_call_table.c

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/sys_call_table.c`
- Purpose: materializes syscall dispatch table.
- Important symbols: `sys_call_table[__NR_syscalls]`, remaps `sys_mmap2/sys_clone/sys_clone3/sys_fork` to arch wrappers.
- Dependencies/integration: included by `entry.S` syscall dispatch; table contents come from generated `asm/syscall_table_32.h`.
- Risks/study notes: table is typeless `void *`, conventional in kernel but easy to misuse; wrapper aliases are essential because assembly fast path expects specific entry stubs.
