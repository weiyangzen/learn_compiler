# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-cam.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-cam.c`
Purpose: MT8195 camera gate provider across main, MRAW, RAWA/RAWB, and YUVA/YUVB domains. Important symbols: shared gate bank, multiple per-compatible `mtk_clk_desc` tables, parents all `top_cam`. Dependencies/integration: DT compatibles `mediatek,mt8195-camsys*`, simple probe/remove. Risks/study notes: no reset descriptor here, unlike MT8188 camera blocks; domain split is broader than MT8192.
