# Research: sources/bpf-next/arch/arm/include/uapi/asm/stat.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/stat.h`
Purpose: ARM `stat`/`stat64` UAPI layout definitions. Important symbols/config: legacy `__old_kernel_stat`, endian-conditional field packing in `struct stat`, padded `struct stat64`, `STAT64_HAS_BROKEN_ST_INO`. Dependencies/integration: syscall ABI for file metadata and compat behavior. Risks/study: padding and endian branches are easy ABI footguns; comments explain why the odd layout persists.
