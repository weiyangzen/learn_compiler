# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-ipe.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-ipe.c`
Purpose: MT8195 IPE gate provider. Important symbols: one no-setclr bank and five gates sourced from `top_ipe`. Dependencies/integration: DT compatible `mediatek,mt8195-ipesys`, simple probe/remove. Risks/study notes: simpler than MT8188/8192 IPE variants; no reset handling is present.
