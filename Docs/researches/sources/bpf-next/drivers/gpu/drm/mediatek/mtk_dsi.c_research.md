# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dsi.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dsi.c`
Purpose: MediaTek MIPI-DSI host/bridge driver that programs DSI controller registers, PHY timings, command queue, IRQ handling, and DRM bridge/encoder lifecycle. Important symbols: `struct mtk_dsi`, per-SoC `struct mtk_dsi_driver_data`, timing helpers like `mtk_dsi_phy_timconfig()`, video timing setup paths, host transfer path `mtk_dsi_host_transfer()`, and bridge callbacks in `mtk_dsi_bridge_funcs`. Dependencies: Linux clk/phy/reset/platform APIs, DRM bridge/connector/encoder helpers, MIPI DSI core, and MediaTek DRM helpers (`mtk_find_possible_crtcs`, DDP start/stop entry points). Integration role: exposes a `mipi_dsi_host`, attaches downstream panel/bridge from DT, participates in component binding, and is also callable from the DDP side via `mtk_dsi_ddp_start/stop()`. Risks/study notes: power/refcount and `enabled` state are separate; mode switching for command reads temporarily stops video mode; timeout recovery hard-resets the engine; per-SoC register offsets/features (`has_shadow_ctl`, `cmdq_long_packet_ctl`, `support_per_frame_lp`) materially change behavior.
