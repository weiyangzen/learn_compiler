# Research: sources/bpf-next/arch/arm/include/uapi/asm/fcntl.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/fcntl.h`
Purpose: ARM-specific UAPI open flag additions before falling back to generic `fcntl`. Important symbols/config: `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`. Dependencies/integration: included by userspace and compat layers expecting ARM-specific constants. Risks/study: numeric values are ABI.
