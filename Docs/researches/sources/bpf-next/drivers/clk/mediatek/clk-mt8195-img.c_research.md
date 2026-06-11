# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-img.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-img.c`
Purpose: MT8195 image subsystem gate provider for main imgsys, DIP top/NR, and WPE block. Important symbols: one shared gate bank, four descriptors, parents `top_img`. Dependencies/integration: DT compatibles `mediatek,mt8195-imgsys*`, simple probe/remove. Risks/study notes: naming shows MT8195 splits image subdomains by compatible rather than by separate register layouts.
