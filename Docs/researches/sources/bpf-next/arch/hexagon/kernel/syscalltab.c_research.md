# Research: sources/bpf-next/arch/hexagon/kernel/syscalltab.c

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/kernel/syscalltab.c`
Purpose: syscall table definition plus one arch-specific wrapper syscall. Key items: aliases `sys_mmap2` to `sys_mmap_pgoff`, defines `SYSCALL_DEFINE6(hexagon_fadvise64_64)` calling `ksys_fadvise64_64`, aliases `sys_sync_file_range` to `sys_sync_file_range2`, and populates `sys_call_table` from `asm/syscall_table_32.h`. Dependencies/integration: consumed by `do_trap0()`. Risks/study: the table is an array of `void *`, matching the custom `syscall_fn` dispatch cast.
