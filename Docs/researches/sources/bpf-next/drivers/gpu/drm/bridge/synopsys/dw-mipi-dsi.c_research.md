# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-mipi-dsi.c

Source group: `group-001620-73ff815a968c`
Grouped report: `Docs/researches/groups/group-001620-73ff815a968c_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-mipi-dsi.c`
Purpose: generic Synopsys DW MIPI DSI host/bridge driver for the older controller generation, with DRM bridge integration and optional dual-DSI operation.

- Important symbols: `struct dw_mipi_dsi` stores controller state plus optional `master/slave` links. Exported APIs are `dw_mipi_dsi_probe/remove/bind/unbind/set_slave/get_bridge`.
- Host path: `dw_mipi_dsi_host_attach/detach/transfer()` implement MIPI DSI host operations. `dw_mipi_dsi_write()` and `dw_mipi_dsi_read()` access generic packet FIFOs, while `dw_mipi_message_config()` switches LP/HS command behavior per message.
- Bridge path: `mode_set` caches the adjusted mode; `atomic_pre_enable` programs clocks/PHY/timings and leaves the link in command mode; `atomic_enable` switches to video mode; `atomic_post_disable` unwinds power and clocks.
- Timing/config: `dw_mipi_dsi_init()`, `dw_mipi_dsi_dpi_config()`, `dw_mipi_dsi_video_packet_config()`, `dw_mipi_dsi_line_timer_config()`, `dw_mipi_dsi_vertical_timing_config()`, and `dw_mipi_dsi_dphy_timing_config()` translate DRM mode + DSI format into controller/PHY programming.
- Dependencies: DRM bridge + MIPI DSI host frameworks, platform `dw_mipi_dsi_plat_data` with mandatory PHY ops (`init`, `get_lane_mbps`, `get_timing`) and optional host/mode helpers, runtime PM, optional reset control, optional debugfs.
- Integration role: reusable controller core used by SoC-specific wrappers that provide PHY math and possibly bus format negotiation/mode fixups.
- Risks: several `TODO` comments admit incomplete algorithms, especially non-burst packet sizing, timeout computations, and panel-dependent LP behavior. Many PHY callback failures only emit debug logs and continue. Dual-DSI mirrors packets/config to the slave but centralizes reads on the master, so split-link corner cases deserve scrutiny.
- Study notes: the high-level enable sequence is `bridge pre_enable -> dw_mipi_dsi_mode_set() -> PHY init/enable -> wait two frames -> command mode`, then `atomic_enable -> video mode`. Debugfs can force video pattern generator bits directly in `DSI_VID_MODE_CFG`.
