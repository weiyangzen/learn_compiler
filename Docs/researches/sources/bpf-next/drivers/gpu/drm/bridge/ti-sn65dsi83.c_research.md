# Research: sources/bpf-next/drivers/gpu/drm/bridge/ti-sn65dsi83.c

Source group: `group-001621-0350bfa6a69a`
Grouped report: `Docs/researches/groups/group-001621-0350bfa6a69a_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-sn65dsi83.c`
- Purpose: TI SN65DSI83/84 DSI-to-LVDS bridge driver with explicit PLL/range programming, LVDS format selection, DT-driven signal/termination tuning, and fault recovery through IRQ or polling.
- Important symbols/config: `struct sn65dsi83` stores bridge state, DSI attachment, downstream panel bridge, power/reset resources, LVDS dual-link config, VOD/termination selections, and monitoring work. `sn65dsi83_atomic_pre_enable()` is the main register program path; `sn65dsi83_get_lvds_range()/get_dsi_range()/get_dsi_div()` derive PLL and clock fields; `sn65dsi83_handle_errors()` plus `reset_work` trigger `drm_bridge_helper_reset_crtc()` on link faults.
- Dependencies: I2C regmap with explicit readable/writeable/volatile ranges, GPIO/regulator power control, OF graph, `mipi_dsi`, DRM bridge helper reset support, IRQ/workqueue infrastructure, and LVDS bus-format propagation through bridge state.
- Integration role: Registers as an LVDS DRM bridge, attaches downstream panel/bridge from DT port 2, and creates a DSI device on the upstream host from DT port 0. If IRQ is absent, it polls bridge health every second.
- Risks/study notes: Error handling is aggressive and can asynchronously reset the whole output pipe. The driver intentionally ignores `PLL_UNLOCK` because of known false positives on some hardware. DT parsing is subtle: VOD swing selection is table-based, dual-link pixel ordering comes from LVDS helper APIs, and `sn65dsi83_parse_lvds_endpoint()` assumes endpoint availability for both channels, which is worth scrutinizing on single-link designs.
