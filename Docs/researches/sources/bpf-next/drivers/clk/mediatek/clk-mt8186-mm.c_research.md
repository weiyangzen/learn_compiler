# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-mm.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-mm.c`
Purpose: registers MT8186 multimedia/display-domain gate clocks. Important symbols/config: `mm0_cg_regs` and `mm1_cg_regs` cover DISP mutex, buses, overlays, RDMA/WDMA/RSZ/AAL/CCORR/COLOR/DSC/GAMMA/POSTMASK/DITHER, DSI, SMI, fake engines, and a `26M` support clock; all are parented by `top_disp`. Dependencies/integration: platform-device based via `mtk_clk_pdev_probe/remove`; depends on `top_disp` from topckgen. Risks/study notes: display enable sequencing likely spans this file plus DSI/DPI leaf drivers not shown here.
