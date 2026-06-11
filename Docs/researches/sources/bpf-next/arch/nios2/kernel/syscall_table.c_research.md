# Research: sources/bpf-next/arch/nios2/kernel/syscall_table.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/syscall_table.c`
Purpose: defines the syscall dispatch table. It aliases `sys_mmap2` and `sys_clone3`, pre-fills the table with `sys_ni_syscall`, then includes generated `asm/syscall_table_32.h`. Integration role: assembly syscall entry indexes into this array; risk: table shape must match `__NR_syscalls`.
