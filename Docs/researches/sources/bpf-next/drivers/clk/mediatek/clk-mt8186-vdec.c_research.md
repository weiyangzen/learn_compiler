# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-vdec.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-vdec.c`
Purpose: MT8186 video decoder gate registration across several sub-banks. Important symbols/config: four register banks mix `setclr_inv` and `no_setclr_inv` semantics; `vdec_clks[]` exports decoder core, active, engine, mini-MDP config, latency-path, and LARB1 gates, all parented by `top_vdec`. Dependencies/integration: compatible `mediatek,mt8186-vdecsys`, using `mtk_clk_simple_probe`. Risks/study notes: this file splits one IP into multiple control banks, so enable sequencing may span several clocks rather than a single master gate.
