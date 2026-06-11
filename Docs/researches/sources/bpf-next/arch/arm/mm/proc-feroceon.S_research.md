# Research: sources/bpf-next/arch/arm/mm/proc-feroceon.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-feroceon.S`
- Purpose: Marvell Feroceon backend with runtime cache-geometry discovery, optional L2 handling, and range-based maintenance variants.
- Key symbols/config: `cpu_feroceon_proc_init()` computes set/way parameters into `__cache_params_loc`; there are normal and `range_` DMA/cache helpers; `cpu_feroceon_switch_mm` reuses `__flush_whole_cache`; optional `CONFIG_CACHE_FEROCEON_L2` paths clean L2 too.
- Dependencies/integration: Exports either `feroceon_cache_fns` or `feroceon_range_cache_fns` through proc-info entries for different CPU IDs; suspend/resume mirrors ARM926 style.
- Risks/study notes: Range maintenance relies on privileged CP15 range ops bracketed by IRQ masking. The file mixes CPU identification, L1 geometry discovery, and optional L2 policy, so config matrix complexity is high.
