# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdec.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-vdec.c`
Purpose: MT8195 video decoder provider split into normal, `core1`, and `soc` domains. Important symbols: three inverted banks, three gate arrays, three descriptors matched by compatible. Dependencies/integration: DT compatibles `mediatek,mt8195-vdecsys`, `..._core1`, and `..._soc`, parent `top_vdec`, simple probe/remove. Risks/study notes: compared with MT8192/8188, this variant removes active/eng sub-gates and instead splits full instances by compatible/domain.
