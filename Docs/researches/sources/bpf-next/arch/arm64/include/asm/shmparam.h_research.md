# Research: sources/bpf-next/arch/arm64/include/asm/shmparam.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/shmparam.h`
Purpose: shared-memory alignment constants. It defines `COMPAT_SHMLBA` as `4 * PAGE_SIZE` for compat IPC and otherwise defers to generic `SHMLBA`. Integration: user ABI detail for SysV SHM alignment.
