# Research: sources/bpf-next/drivers/clk/ti/autoidle.c

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/ti/autoidle.c`
- Provides global autoidle management for TI/OMAP clocks, both through per-clock `clk_hw_omap` ops (`allow_idle`/`deny_idle`) and through a generic DT-discovered list of registers carrying `ti,autoidle-shift`.
- Key symbols are `struct clk_ti_autoidle`, the global `autoidle_clks` list and `autoidle_spinlock`, `_omap2_clk_{deny,allow}_idle()`, `of_ti_clk_autoidle_setup()`, and the top-level `omap2_clk_enable_autoidle_all()` / `omap2_clk_disable_autoidle_all()`.
- Dependencies are TI low-level register ops and the OMAP clock wrapper types; visible risk is unbalanced usage causing `autoidle_count` underflow because `_omap2_clk_allow_idle()` decrements without a guard.
