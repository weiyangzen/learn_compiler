# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vdec.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-vdec.c`
Purpose: video decoder clock provider for two decoder domains (`vdecsys-soc` and `vdecsys`). Important symbols: three gate register banks using inverted set/clr ops, separate `vdec1_clks` and `vdec2_clks`, per-compatible `mtk_clk_desc`. Dependencies/integration: DT compatibles `mediatek,mt8188-vdecsys-soc` and `mediatek,mt8188-vdecsys`, parent `top_vdec`, simple probe/remove. Risks/study notes: inverted gate ops are hardware-specific; mixing bank 0/1/2 bits or compatibles would mis-wire whole decoder instances.
