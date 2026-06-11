# Research: sources/bpf-next/arch/arm/kernel/head-nommu.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/head-nommu.S`
Purpose: non-MMU ARM kernel entry and optional MPU setup path. Important symbols/config: `stext`, `secondary_startup`, `__after_proc_init`, PMSAv7/PMSAv8 MPU setup routines, and included `head-common.S`. Dependencies/integration: used on NOMMU/MPU systems, sharing processor lookup and C handoff with the MMU head but configuring control registers/MPU instead of page tables. Risks/study: many branches depend on CPU class (`CP15`, `V7M`, PMSA version); study with the relevant config in mind.
