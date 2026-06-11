# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-topckgen.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-topckgen.c`
Purpose: full MT8195 top clock generator, analogous to MT8188 but larger: fixed clocks, factors, muxes, composite audio dividers, GPU fast-ref mux, and top gates. Important symbols: extensive parent arrays; `top_mtk_muxes`, `top_adj_divs`, `top_clks`; `clk_mt8195_reg_mfg_mux_notifier`; manual probe/remove with ordered registration and unwind. Dependencies/integration: DT compatible `mediatek,mt8195-topckgen`, common mux/composite helpers, shared spinlock, and nearly all MT8195 leaf clock drivers consume parents from here. Risks/study notes: this is the key integration root; it encodes critical-clock policy, explicit DP/eDP parent indexing, many rate-propagation choices, and a bespoke GPU notifier path.
