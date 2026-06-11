# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-venc.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-venc.c`
Purpose: MT8188 video encoder gate driver. Important symbols: single inverted gate bank `venc1_cg_regs`, seven encoder/JPEG/GALS gates, single OF-compatible descriptor. Dependencies/integration: DT compatible `mediatek,mt8188-vencsys`, parent `top_venc`, simple probe/remove. Risks/study notes: small and table-driven; incorrect inversion or bit positions would silently flip encoder clock semantics.
