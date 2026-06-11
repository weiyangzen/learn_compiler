# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-apmixedsys.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-apmixedsys.c`
Purpose: MT8188 apmixed provider for PLL roots plus a small gate controlling `pll_ssusb26m_en`. Important symbols/config: `apmixed_clks[]` contains one gate on `clk26m`; `plls[]` defines ETH, MSDC, TVDPLL1/2, MM, MAIN, IMG, UNIV, ADSP, APLL1-5, and MFG PLLs with MT8188-specific integer-bit and enable-bit fields; probe allocates clock data, registers PLLs then gates, adds the provider, and stores drvdata for remove. Dependencies/integration: uses `clk-pll.h`, `clk-gate.h`, `clk-mtk.h`, and DT IDs from `mediatek,mt8188-clk.h`; it is the upstream root for later MT8188 top/leaf drivers not shown here. Risks/study notes: the PLL description includes explicit `_pll_en_bit` data even when most enable registers are zeroed by the macro call, so this file is worth close comparison with hardware docs when debugging bring-up or suspend/resume issues.
