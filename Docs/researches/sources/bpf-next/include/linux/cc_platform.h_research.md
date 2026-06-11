# Research: sources/bpf-next/include/linux/cc_platform.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/cc_platform.h`
Purpose: architecture-neutral API for querying active confidential-computing attributes. Important symbols are `enum cc_attr` and CONFIG-gated `cc_platform_has/set/clear()`. Dependencies are minimal; integration role is a common feature query layer for code that needs to adapt to SME/SEV/TDX/SNP-like environments. Risk/study note: semantics are “feature currently active,” not merely supported by hardware.
