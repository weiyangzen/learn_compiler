# Research: sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9211.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9211.c`
- Purpose: LT9211 bridge driver for the currently supported path `1xDSI -> 1xLVDS`, despite the chip supporting more conversions.
- Important symbols/config: paged regmap with explicit readable/writable windows; `struct lt9211` stores DSI device, downstream panel bridge, reset GPIO, `vccio` regulator, and LVDS dual-link / pixel-order flags derived from DT.
- Core flow: probe gets reset GPIO, parses DT for `vccio`, dual-link LVDS topology, downstream panel/bridge, and attaches to the MIPI DSI host. Atomic enable powers `vccio`, deasserts reset, inspects output bus format/flags from bridge state, reads chip ID, runs a fixed sequence of RX/timing/PLL/TX programming steps, and enables LVDS output.
- Dependencies/integration: DRM atomic bridge state is important here because LVDS JEIDA/SPWG and DE polarity are taken from `output_bus_cfg`; MIPI DSI host attach; panel bridge creation via `devm_drm_panel_bridge_add()`.
- Risks: the driver assumes RGB888 DSI input only; enable path has many early returns after enabling regulator/reset with no local unwind; chip ID check ignores `REG_CHIPID2_VALUE` even though it is defined.
- Study notes: `lt9211_autodetect_rx()` is notable because it validates detected DSI width/height/format against the adjusted mode before proceeding. This is one of the few bridge drivers here that cross-checks incoming stream characteristics.
