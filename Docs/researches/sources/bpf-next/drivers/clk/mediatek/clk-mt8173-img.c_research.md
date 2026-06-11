# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8173-img.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8173-img.c`
Purpose: simple MT8173 image-subsystem gate registration. Important symbols/config: one set/clr/status bank drives gates for SMI, camera, sensor, CAMSV, and FD; `GATE_DUMMY` reserves `CLK_DUMMY`; all functional parents are `mm_sel` except sensor timing using `camtg_sel`. Dependencies/integration: wired into `mtk_clk_simple_probe` under `mediatek,mt8173-imgsys`; depends on topckgen providing `mm_sel` and `camtg_sel`. Risks/study notes: the driver variable is named `clk_mt8173_vdecsys_drv` and the module description says “vdecsys clocks driver”, both likely copy/paste leftovers and worth ignoring when tracing functionality.
