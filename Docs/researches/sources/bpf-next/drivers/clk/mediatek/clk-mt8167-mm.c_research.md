# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8167-mm.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8167-mm.c`
Purpose: registers multimedia-domain gates for MT8167, split across two MM register banks. Important symbols/config: `mm0_cg_regs` and `mm1_cg_regs` cover MDP, display, DSI/DPI/LVDS/HDMI paths; `mm_clks[]` enumerates a large gate set with parents like `smi_mm`, `dsi0_lntc_dsick`, `rg_fdpi0`, `vpll_dpix`, `apll12_div6`; the driver uses `platform_device_id` plus `mtk_clk_pdev_probe/remove` instead of OF match data. Dependencies/integration: depends on platform-device instantiation and the MT8167 main clock driver for all parents. Risks/study notes: the mix of display-pixel and memory-bus parents makes this file useful when tracing end-to-end display/HDMI clock routing; note the parent string `hdmtx_dig_cts` should be verified against upstream providers when auditing.
