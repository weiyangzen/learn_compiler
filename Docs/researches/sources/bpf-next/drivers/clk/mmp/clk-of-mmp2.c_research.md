# Research: sources/bpf-next/drivers/clk/mmp/clk-of-mmp2.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-of-mmp2.c`
- Purpose: top-level OF clock init for MMP2/MMP3, assembling fixed clocks, PLLs, factors, muxes, dividers, gates, resets, and PM domains from large static descriptor tables.
- Important symbols: `struct mmp2_clk_unit` extends `mmp_clk_unit` with mapped `mpmu/apmu/apbc` bases and genpd state; init stages are split across `mmp2_main_clk_init()`, `mmp2_apb_periph_clk_init()`, `mmp2_axi_periph_clk_init()`, `mmp2_clk_reset_init()`, and `mmp2_pm_domain_init()`.
- Dependencies/integration: DT compatibles `"marvell,mmp2-clock"` and `"marvell,mmp3-clock"`; relies on dt-bindings clock/power IDs, helper constructors from `clk.c`, `clk-pll.c`, `clk-frac.c`, `clk-mix.c`, reset registration, and `mmp_pm_domain_register()`.
- Risks/study notes: several clocks are registered without storing handles in `clk_table` when `id == 0`, so they only exist as named intermediate parents; error handling in `mmp2_clk_init()` cleans mappings but not already-registered clocks/providers; PM domain bit patterns are opaque magic constants and worth cross-checking against datasheets.
