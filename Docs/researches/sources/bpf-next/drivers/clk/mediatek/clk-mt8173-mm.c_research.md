# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8173-mm.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8173-mm.c`
Purpose: registers the large MT8173 multimedia clock gate set for display/MDP/HDMI/LVDS blocks. Important symbols/config: two gate banks (`mm0_cg_regs`, `mm1_cg_regs`) enumerate display pipelines, MDP engines, split/merge/OD units, DSI/DPI, HDMI audio/pixel/pll/HDCP, and SMI LARB4; parent names mix `mm_sel`, `dpi0_sel`, `lvds_pxl`, `hdmi_sel`, `apll1/2`, etc. Dependencies/integration: uses `platform_device_id` with `mtk_clk_pdev_probe/remove`, so platform-device naming matters; parents come from topckgen. Risks/study notes: this file is a good map of the multimedia hardware block graph, but not the rate-selection graph; that lives in the topckgen mux/factor definitions.
