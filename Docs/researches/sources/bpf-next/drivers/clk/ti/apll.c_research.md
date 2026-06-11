# Research: sources/bpf-next/drivers/clk/ti/apll.c

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/ti/apll.c`
- Contains two APLL implementations: DRA7 APLL enable/disable logic using lock polling and OMAP2 APLL support with fixed-rate recalc plus autoidle hooks; both are registered from DT setup helpers.
- Important symbols are `dra7_apll_enable()/disable()/is_enabled()`, `omap_clk_register_apll()`, `of_dra7_apll_setup()`, `omap2_apll_*` ops, and `omap2_apll_hwops`; these rely on `struct clk_hw_omap`, `struct dpll_data`, and low-level TI clock register access via `ti_clk_ll_ops`.
- Integration is with TI’s legacy OMAP clock framework and DT-based early registration (`CLK_OF_DECLARE`); visible risk is `omap2_apll_set_autoidle()` reading `autoidle_reg` but writing back through `control_reg`, which is unusual enough to merit verification against hardware docs.
