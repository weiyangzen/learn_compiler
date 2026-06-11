# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8167-mfgcfg.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8167-mfgcfg.c`
Purpose: gate-only GPU/mfg clock driver for MT8167. Important symbols/config: `mfg_cg_regs` defines one register bank; `mfg_clks[]` gates bus AXI, memory, 3D core, and 26 MHz support clocks with parents `ahb_infra_sel`, `gfmux_emi1x_sel`, `mfg_mm`, and `clk26m_ck`. Dependencies/integration: uses `mtk_clk_simple_probe` for compatible `mediatek,mt8167-mfgcfg`, with all source clocks resolved in the MT8167 top domain. Risks/study notes: because GPU power/performance depends on both `mfg_mm` and these gates, failures often come from parent-rate selection rather than the gate bits themselves.
