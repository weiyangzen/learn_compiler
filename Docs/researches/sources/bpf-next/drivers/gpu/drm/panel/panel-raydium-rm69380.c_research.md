# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm69380.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm69380.c`
- Purpose: DRM driver for RM69380 panels, including optional dual-DSI registration and a DCS backlight; the visible target is Lenovo J716F EDO.
- Important symbols/config: `struct rm69380_panel` stores two DSI endpoints and two regulators (`vddio`, `avdd`); `rm69380_on()` uses one `mipi_dsi_multi_context` and conditionally toggles LPM on both DSI devices.
- Dependencies/integration: Secondary DSI is discovered through OF graph port 1 and created with `devm_mipi_dsi_device_register_full()`. The panel uses `drm_connector_helper_get_modes_fixed()` for a fixed 2560x1600@90 mode.
- Risks: Only `dsi[0]` is used to send commands in `rm69380_on()/off()`, so secondary-link programming depends on host-side dual-DSI behavior rather than explicit mirrored writes. Probe/removal also rely on devm-managed attach for both links.
- Study notes: `prepare_prev_first` is enabled, and reset timing is relatively long. The driver exposes 11-bit effective brightness (`max_brightness = 2047`) via DCS large-brightness commands.
