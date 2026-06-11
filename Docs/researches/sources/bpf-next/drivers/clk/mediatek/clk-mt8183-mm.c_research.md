# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-mm.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-mm.c`
Purpose: registers the MT8183 multimedia clock leaf gates. Important symbols/config: `mm0_cg_regs`/`mm1_cg_regs` enumerate SMI/LARB/GALS, MDP pipeline, DISP blocks, DSI/DPI/DBI, and MMSYS helpers; most parents are `mm_sel`, with interface clocks like `dpi0_sel` or `f_f26m_ck` for specific outputs. Dependencies/integration: platform-device based via `mtk_clk_pdev_probe/remove`; parents come from the MT8183 top clock driver. Risks/study notes: this file is dense but mechanically simple; cross-domain GALS clocks highlight the split between multimedia and IPU/camera fabrics.
