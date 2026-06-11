# Research: sources/bpf-next/arch/microblaze/kernel/syscall_table.S

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/syscall_table.S`
Assembly definition of `sys_call_table` by including generated `asm/syscall_table.h`. This is the dispatch table consumed by `_user_exception` in `entry.S`; generation correctness is the main dependency.
