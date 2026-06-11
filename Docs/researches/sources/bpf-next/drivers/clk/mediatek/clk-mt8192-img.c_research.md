# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-img.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-img.c`
Purpose: MT8192 image subsystem provider for two image blocks. Important symbols: one gate bank, `img_clks` and `img2_clks`, two descriptors selected by compatible, common parent `img1_sel`. Dependencies/integration: DT compatibles `mediatek,mt8192-imgsys` and `...imgsys2`, simple probe/remove. Risks/study notes: `img2` still uses parent `img1_sel`, so naming is not a reliable indicator of independent parent topology.
