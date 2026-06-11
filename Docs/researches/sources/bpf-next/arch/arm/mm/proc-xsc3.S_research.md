# Research: sources/bpf-next/arch/arm/mm/proc-xsc3.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/proc-xsc3.S`
Purpose: Intel/Marvell XScale3 MMU/cache backend with cache/TLB maintenance, DMA helpers, suspend/resume, and proc-info registration. Important symbols: `cpu_xsc3_*`, cache routines like `xsc3_flush_*`, `xsc3_dma_*`, `cpu_xsc3_set_pte_ext`, `__xsc3_setup`, and `xsc3_proc_info`; memory-type translation is table-driven via `cpu_xsc3_mt_table`. Dependencies/integration: uses `proc-macros.S`, cp15/cp14 register programming, XScale-style `xscale_set_pte_ext_*` macros, and registers `xsc3_processor_functions` plus `xsc3_cache_fns`/`xsc3_mc_user_fns`. Risks/study notes: cache/TLB semantics differ from classic XScale and include L2/coherency bits; PTE encoding and reset/setup paths are architecture-specific enough that reuse across ARMv5 variants is unsafe.
