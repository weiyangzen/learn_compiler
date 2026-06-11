# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mfg.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-mfg.c`
Purpose: single-gate GPU clock driver for MT8192. Important symbols: `GATE_MFG` with `CLK_SET_RATE_PARENT`, one `mfg_bg3d` gate sourced from `mfg_pll_sel`. Dependencies/integration: DT compatible `mediatek,mt8192-mfgcfg`, simple probe/remove. Risks/study notes: pairing with `clk-mt8192.c` is essential because that file defines the two-stage MFG reference/PLL muxing.
