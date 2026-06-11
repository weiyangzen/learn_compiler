# Research: sources/bpf-next/arch/arm/mm/proc-arm940.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm940.S`
- Purpose: ARM940T noMMU MPU backend with whole-cache operations only.
- Key symbols/config: `__arm940_setup` programs separate I/D protection areas, enables cacheability for RAM/FLASH, and sets up default permissions; `define_processor_functions(... nommu=1)`.
- Dependencies/integration: Integrates with noMMU processor tables and `arm940_cache_fns`; no page-table or TLB function tables are exported.
- Risks/study notes: Range cache/DMA operations deliberately degrade to full-cache sweeps because fine-grained maintenance is unavailable. Region setup depends on compile-time memory constants and `pr_val` from `proc-macros.S`.
