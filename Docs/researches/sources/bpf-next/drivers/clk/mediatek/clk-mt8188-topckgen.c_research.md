# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-topckgen.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-topckgen.c`
Purpose: main MT8188 top clock generator: fixed clocks, fixed factors, muxes, composite dividers, a special GPU fast-ref mux, and top-level gates. Important symbols: large parent-name tables; `top_fixed_clks`, `top_divs`, `top_mtk_muxes`, `top_adj_divs`, `top_clks`; `clk_mt8188_reg_mfg_mux_notifier`; explicit manual probe/remove with staged registration and unwind. Dependencies/integration: DT compatible `mediatek,mt8188-topckgen`, common MediaTek mux/composite helpers, `clk_mux_ops`, `of_clk_add_hw_provider`; supplies parents consumed by nearly every MT8188 leaf clock driver. Risks/study notes: this is the integration center; indexed DP/eDP parents intentionally bias PLL choice, critical muxes must not be disabled, and the hand-rolled probe path makes registration-order and unwind correctness important.
