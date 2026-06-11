# Research: sources/bpf-next/arch/csky/kernel/syscall_table.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/syscall_table.c`
Builds the syscall dispatch table. It aliases `sys_fadvise64_64` and `sys_sync_file_range` to arch-specific entrypoints, fills unspecified slots with `sys_ni_syscall`, and includes the generated table header. This is the authoritative dispatch array for `entry.S`.
