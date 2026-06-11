# Research: sources/bpf-next/arch/arm/mm/proc-arm740.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm740.S`
- Purpose: ARM740T noMMU MPU-style backend with explicit protection-area setup instead of page-table work.
- Key symbols/config: `__arm740_setup` programs CP15 area registers from `CONFIG_DRAM_BASE/SIZE` and `CONFIG_FLASH_MEM_BASE/SIZE`; `define_processor_functions(... nommu=1)`.
- Dependencies/integration: Tied to noMMU flow from `nommu.c`; cache model only (`v4_cache_fns`) is exported in proc-info, with no TLB/user function tables.
- Risks/study notes: Memory map correctness depends directly on Kconfig constants and power-of-two sizing logic in assembly. There is no runtime validation of region overlap or flash size sanity.
