# Research: sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_dpllcore.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clkt2xxx_dpllcore.c`
Purpose: implements composite DPLL/core-clock rate recalculation and reprogramming for OMAP2xxx. Important symbols: `dpll_core_ck`, `omap2xxx_clk_get_core_rate()`, `omap2_dpllcore_round_rate()`, `omap2_reprogram_dpllcore()`, `omap2xxx_clkt_dpllcore_init()`. Dependencies/integration: relies on PRCM set data, CM register helpers, SDRC reprogramming, and DPLL metadata in `clk_hw_omap`. Risks/study notes: switching between DPLL and DPLLx2 sources is tightly coupled to SDRAM controller retiming; the code mixes policy and hardware sequencing, so it is central to DVFS correctness.
