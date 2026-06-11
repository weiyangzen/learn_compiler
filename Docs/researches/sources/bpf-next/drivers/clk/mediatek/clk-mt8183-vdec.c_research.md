# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-vdec.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-vdec.c`
Purpose: MT8183 video decoder gate registration. Important symbols/config: two inverted set/clear gate banks export `vdec_vdec` and `vdec_larb1`, both parented by `mm_sel`. Dependencies/integration: simple-probe compatible `mediatek,mt8183-vdecsys`. Risks/study notes: very small leaf driver; enable polarity is inverted.
