# Research: sources/bpf-next/arch/sh/kernel/syscalls_32.S

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/syscalls_32.S`
- Purpose: materializes `sys_call_table` in assembly by including generated `asm/syscall_table.h`.
- Integration: consumed by `system_call` in `entry-common.S`; tightly coupled to the generated header from `syscalls/Makefile`.
