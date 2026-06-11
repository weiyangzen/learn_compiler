# Research: sources/bpf-next/drivers/gpu/drm/bridge/waveshare-dsi.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/waveshare-dsi.c`
- Purpose: I2C-controlled Waveshare DSI-to-DPI bridge driver that also exposes a backlight and attaches to a remote MIPI DSI host plus downstream panel bridge.
- Important symbols/config: `struct ws_bridge` tracks regmap, backlight, next bridge; `ws_bridge_attach_dsi()` registers a synthetic DSI device, sets RGB888/video/non-continuous clock flags, and reads lane count from DT with fallback to 2 lanes; enable/disable toggles register `0xad` plus backlight, and backlight writes brightness through `0xab`/`0xaa`.
- Dependencies/integration/risk/study notes: depends on regmap, I2C, MIPI DSI host APIs, panel bridge conversion, backlight framework, DT graph; integration role is a simple DRM bridge of type `DRM_MODE_CONNECTOR_DPI`; risks are probe-time register writes without validation/documentation, no detach/remove path beyond devm, and backlight/register write failures are ignored.
