# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-cam.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-cam.c`
Purpose: camera gate provider for MT8192 main camsys and three raw subdomains. Important symbols: `cam_cg_regs`, `GATE_CAM`, four `mtk_clk_desc` objects keyed by compatible, all parents `cam_sel`. Dependencies/integration: DT compatibles `mediatek,mt8192-camsys*`, simple probe/remove. Risks/study notes: clean predecessor of later MT8188/8195 camera drivers; useful for studying SoC evolution in gate naming and domain split.
