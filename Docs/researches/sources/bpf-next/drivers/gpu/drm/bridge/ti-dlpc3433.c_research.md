# Research: sources/bpf-next/drivers/gpu/drm/bridge/ti-dlpc3433.c

Source group: `group-001621-0350bfa6a69a`
Grouped report: `Docs/researches/groups/group-001621-0350bfa6a69a_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/ti-dlpc3433.c`
- Purpose: TI DLPC3433 display-controller bridge driver that powers up the chip, validates device ID, programs image geometry and source selection over I2C/regmap, and bridges a MIPI DSI input toward a downstream DRM bridge.
- Important symbols/config: `enum cmd_registers` names the command interface. `struct dlpc` holds the bridge, downstream bridge, host-node/DSI attachment, mode cache, GPIO/regulators, and regmap. `dlpc_atomic_enable()` writes crop/display/input-size payloads with `regmap_noinc_write()`, selects external DSI video, and enables RGB LEDs. `dlpc3433_parse_dt()` resolves supplies, enable GPIO, downstream bridge, DSI lane count, and upstream DSI host.
- Dependencies: I2C regmap with no-increment multibyte command writes, DRM atomic bridge helpers, OF graph, MIPI DSI attach, GPIO, and two regulators.
- Integration role: Probed as an I2C bridge, attaches to an upstream MIPI DSI host via a synthetic DSI device and to a downstream bridge via port 1. The DRM bridge itself exposes a DSI-end input bus format to the upstream chain.
- Risks/study notes: There is a visible format inconsistency: `dlpc_atomic_get_input_bus_fmts()` advertises `MEDIA_BUS_FMT_RGB888_1X24`, while `dlpc_host_attach()` configures the DSI device as `MIPI_DSI_FMT_RGB565`. Comments around `WR_IMAGE_FREEZE` also conflict with the written values, so the intended freeze polarity deserves verification when studying this driver.
