# Research: sources/bpf-next/drivers/clk/pxa/clk-pxa.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/pxa/clk-pxa.c`
- Purpose: common PXA clock infrastructure for CKEN-based peripheral clocks and shared frequency-switch helpers for PXA2xx cores.
- Important symbols: `struct pxa_clk`, CKEN mux/rate ops (`cken_get_parent`, `cken_recalc_rate`), `clk_pxa_cken_init()`, `clkdev_pxa_register()`, `pxa2xx_core_turbo_switch()`, `pxa2xx_cpll_change()`, `pxa2xx_determine_rate()`.
- Dependencies: generic composite clock registration, PXA SMEMC MDREFR access, inline ARM coprocessor assembly for clock switching.
- Integration role: family files describe clocks/frequency tables and delegate CKEN registration and core clock transition sequences here.
- Risks: runtime clock switching uses low-level assembly and direct SDRAM refresh timing manipulation, so correctness is critical. CKEN clocks multiplex low-power/high-power fixed factors based on callback state, so stale `is_in_low_power` logic would skew rates without changing parents visibly.
- Study notes: CKEN clocks are modeled as composite mux + fixed-factor rate + gate, even though hardware may expose only a gate, because effective source/rate depends on power mode.
