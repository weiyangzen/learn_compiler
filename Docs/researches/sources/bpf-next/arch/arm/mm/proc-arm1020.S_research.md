# Research: sources/bpf-next/arch/arm/mm/proc-arm1020.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-arm1020.S`
- Purpose: ARM1020 CPU backend: cache/TLB/DMA maintenance, MMU switch/set_pte, reset/idle, and processor descriptor data.
- Key symbols/config: `arm1020_*` cache/DMA routines, `cpu_arm1020_switch_mm`, `cpu_arm1020_set_pte_ext`, `__arm1020_setup`, `arm1020_crval`, `__arm1020_proc_info`. Optional behavior via `CONFIG_MMU`, `CONFIG_CPU_ICACHE_DISABLE`, `CONFIG_CPU_DCACHE_DISABLE`, `CONFIG_CPU_CACHE_ROUND_ROBIN`.
- Dependencies/integration: Uses translation helpers from `proc-macros.S`, common abort handlers (`v4t_early_abort`, `legacy_pabort`), and publishes function-table pointers consumed by CPU identification/proc-fns code.
- Risks/study notes: Whole-cache loops are hardcoded to cache geometry constants; if reused on mismatched silicon they would be wrong. Many maintenance sequences interleave write-buffer drains aggressively, showing strong dependency on ARM1020 cache ordering quirks.
