# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-apusys_pll.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-apusys_pll.c`
Purpose: standalone APU PLL provider. Important symbols: custom simplified `PLL` macro for APUSYS PLLs, four PLL descriptions, explicit probe/remove registering only PLLs and HW provider. Dependencies/integration: DT compatible `mediatek,mt8195-apusys_pll`, uses generic `mtk_clk_register_plls`. Risks/study notes: comments explain omitted fields by hardware design, making this file a good reference for reduced-feature PLL definitions.
