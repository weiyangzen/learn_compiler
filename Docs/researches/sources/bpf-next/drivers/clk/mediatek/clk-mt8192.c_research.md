# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192.c`
Purpose: main MT8192 clock tree for topckgen, infra, and peri, combining fixed clocks, factors, muxes, composite audio dividers, top gates, infra gates, and reset mapping. Important symbols: very large parent tables, `top_mtk_muxes`, `top_muxes`, `infra_clks`, `peri_clks`, `top_clks`, `clk_rst_desc`, and `topck_desc` using `clk_notifier_func = clk_mt8192_reg_mfg_mux_notifier` plus `mfg_clk_idx`. Dependencies/integration: DT compatibles `mediatek,mt8192-{infracfg,pericfg,topckgen}`, generic `mtk_clk_simple_probe/remove`, numerous reset binding constants, and shared spinlock `mt8192_clk_lock`. Risks/study notes: central integration file; it mixes critical-clock policy, reset ABI, GPU mux notifier logic, and many parent-rate dependencies, so review it first when tracing SoC-wide clock behavior.
