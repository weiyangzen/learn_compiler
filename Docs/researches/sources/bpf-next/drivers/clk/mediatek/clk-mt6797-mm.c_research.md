# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6797-mm.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6797-mm.c`
- Purpose: MT6797 multimedia/display gate provider.
- Important symbols/config: Two gate banks and a broad `mm_clks[]` set covering MDP, OVL, RDMA/WDMA, DSI/DPI, LARBs, and a few routing/interface clocks.
- Dependencies/integration: Uses platform ID table plus `mtk_clk_pdev_probe`; parents include `mm_sel`, `dpi0_sel`, `mjc_sel`, and `clk26m`.
- Risks: Some later entries are not grouped numerically by shift order, so register/bit auditing must use the actual macro arguments, not visual order.
- Study notes: Compare against MT6795 MM for naming differences like `CCORR`, `DITHER`, `DSC`, and separate interface clocks.
