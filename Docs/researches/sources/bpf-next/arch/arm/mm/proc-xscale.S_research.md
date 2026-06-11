# Research: sources/bpf-next/arch/arm/mm/proc-xscale.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/proc-xscale.S`
Purpose: Original XScale ARMv5 MMU/cache backend implementing reset, cache/TLB maintenance, DMA synchronization, page-table switching, and suspend/resume. Important symbols: `cpu_xscale_*`, `xscale_flush_*`, `xscale_dma_*`, `cpu_xscale_set_pte_ext`, `__xscale_setup`, and `xscale_proc_info`; `clean_d_cache` uses the special alternating `CLEAN_ADDR` workaround. Dependencies/integration: relies on cp15 operations, `proc-macros.S`, and exports many proc-info variants for 80200/IXP/PXA families with optional alternate cache function tables. Risks/study notes: erratum-specific behavior is encoded directly, notably the 80200 A0/A1 DMA workaround and reset caveat for PXA270; the alternating cache-clean region is non-obvious but critical.
