# Research: sources/bpf-next/drivers/gpu/drm/sprd/sprd_dsi.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sprd/sprd_dsi.c`
Purpose: Unisoc MIPI DSI host/encoder implementation, including register access helpers, PHY test-interface regmap emulation, video/cmd packet building, D-PHY init/fini, panel bridge attachment, and MIPI host ops. Important symbols are `sprd_dsi_{init,fini}`, `sprd_dsi_{dpi_video,edpi_video}`, `sprd_dsi_{wr_pkt,rd_pkt}`, encoder enable/disable, and host attach/transfer; dependencies include the DPU, PLL helper, MIPI DSI host/bridge framework, OF graph, and downstream DSI device parameters, and the integration role is the display link between KMS and the panel bridge. Visible risks: `sprd_dsi_context_init()` sets `ctx->enabled = true`, which makes first-time enable look already initialized, and the continuous-clock path appears to write `RF_PHY_CLK_EN` bits into `PHY_CLK_LANE_LP_CTRL`, which merits close review.
