# Research: sources/bpf-next/arch/arm/kernel/atags_proc.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/atags_proc.c`
Purpose: preserves boot ATAGs and exposes them in `/proc/atags`. Important symbols/config: `struct buffer`, `BOOT_PARAMS_SIZE`, `atags_copy`, `save_atags()`, and `init_atags_procfs()` registered as `arch_initcall`. Dependencies/integration: depends on procfs and ATAG parser saving the raw tag block early. Risks/study: fixed-size `atags_copy` truncates anything beyond 1536 bytes; proc export is best-effort and memory-backed.
