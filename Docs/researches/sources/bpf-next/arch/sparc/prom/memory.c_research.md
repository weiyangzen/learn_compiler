# Research: sources/bpf-next/arch/sparc/prom/memory.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/memory.c`
Purpose: populate physical memory bank list from PROM on sparc32. Important symbols: version-specific `prom_meminit_v0()/v2()`, comparator `sp_banks_cmp`, and `prom_meminit()`. Dependencies/integration: reads old linked memory lists or `"available"` property from `memory` node, sorts `sp_banks`, masks lengths to page boundaries, and appends a sentinel. Risks/study notes: only visible for sparc32 build; later MM code such as `srmmu.c` depends on sorted `sp_banks` and sentinel termination.
