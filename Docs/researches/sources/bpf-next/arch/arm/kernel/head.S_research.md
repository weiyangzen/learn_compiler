# Research: sources/bpf-next/arch/arm/kernel/head.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/head.S`
Purpose: primary MMU-enabled ARM kernel bootstrap, page-table construction, CPU init handoff, MMU enable, and secondary CPU bring-up. Important symbols/config: `swapper_pg_dir`, `PG_DIR_SIZE`, `stext`, `__create_page_tables`, `__enable_mmu`, `__turn_mmu_on`, SMP secondary startup, and optional SMP-on-UP fixups. Dependencies/integration: central boot path coupled to procinfo, page-table format, debug LL mapping, and `head-common.S`. Risks/study: one of the most critical files in the arch; address calculations, section mappings, and early identity map behavior are all boot-blocking if wrong.
