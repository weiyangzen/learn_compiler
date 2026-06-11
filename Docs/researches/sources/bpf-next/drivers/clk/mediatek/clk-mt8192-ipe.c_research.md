# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-ipe.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-ipe.c`
Purpose: MT8192 IPE gate provider. Important symbols: one set/clr gate bank, eight functional gates including larbs, SMI subcom, FD/FE/RSC/DPE/GALS, parent `ipe_sel`. Dependencies/integration: DT compatible `mediatek,mt8192-ipesys`, simple probe/remove. Risks/study notes: compared with MT8188/8195, this version exposes more front-end blocks and no reset descriptor.
