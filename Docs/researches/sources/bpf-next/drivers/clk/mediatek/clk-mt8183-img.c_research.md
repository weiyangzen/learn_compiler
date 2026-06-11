# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-img.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-img.c`
Purpose: gate driver for MT8183 image subsystem clocks. Important symbols/config: `img_clks[]` exports larb, DIP, FDVT, DPE, RSC, MFB, WPE A/B, and OWE gates, all with parent `img_sel`, using a standard set/clr bank. Dependencies/integration: attached to `mediatek,mt8183-imgsys` and depends on `img_sel` from the MT8183 main clock file. Risks/study notes: simple structure; useful mainly as the leaf enable map for image hardware blocks.
