# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8173-topckgen.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8173-topckgen.c`
Purpose: the main MT8173 top clock generator description, spanning fixed clocks, derived factors, mux trees, and APLL divider/mux composites. Important symbols/config: `DUMMY_RATE` marks intentionally non-real rates; `fixed_clks` and `top_divs` derive a wide parent namespace from PLL outputs; `top_muxes[]` programs `CLK_CFG_0..13`, using critical flags for `mem_sel`, `ddrphycfg_sel`, `cci400_sel`, and `rtc_sel`; late composite entries build APLL1/2 divider chains and I2S muxes. Dependencies/integration: relies on MT8173 apmixed PLL names and common mux/gate helpers; exported through `mediatek,mt8173-topckgen`. Risks/study notes: many display/audio clocks intentionally do not propagate rate changes, or use dummy-rate roots, so rate observations may not match hardware precisely; inspect comments around `dpi0_sel` before changing propagation semantics.
