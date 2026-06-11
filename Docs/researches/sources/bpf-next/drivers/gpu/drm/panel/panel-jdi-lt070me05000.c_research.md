# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-jdi-lt070me05000.c

Source group: `group-001761-f0bfc4c48481`
Grouped report: `Docs/researches/groups/group-001761-f0bfc4c48481_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-jdi-lt070me05000.c`
- Purpose: DRM MIPI-DSI panel driver for the JDI LT070ME05000 WUXGA panel, including a DCS-backed backlight implementation.
- Important symbols: `struct jdi_panel` stores bulk regulators (`vddp`, `iovcc`), three GPIOs (`enable`, `reset`, `dcdc-en`), a backlight device, and a single mode. `jdi_panel_init()` sends the panel setup sequence; `dsi_bl_ops` maps backlight brightness reads/writes to `MIPI_DCS_GET/SET_DISPLAY_BRIGHTNESS`.
- Configuration/data: probe hardcodes 4 lanes, RGB888, and `MIPI_DSI_MODE_VIDEO_HSE | MIPI_DSI_MODE_VIDEO | MIPI_DSI_CLOCK_NON_CONTINUOUS`. The only mode is `1200x1920`, and a local helper registers a raw backlight with max brightness 255.
- Dependencies/integration: uses bulk regulator APIs, GPIO sequencing, DSI DCS/generic writes, and a driver-created backlight rather than `drm_panel_of_backlight()`. `prepare()` powers rails, toggles GPIOs, runs init, then calls `jdi_panel_on()`. `enable()/disable()` only gate backlight state.
- Risks/study notes: `dsi_dcs_bl_update_status()` and `dsi_dcs_bl_get_brightness()` temporarily clear `MIPI_DSI_MODE_LPM`, so brightness I/O is expected in HS mode even though panel init uses LPM. In `prepare()`’s error path, `ret` is overwritten by `regulator_bulk_disable()` if poweroff fails, which can hide the original init/on failure reason. This file is a good reference for integrating DCS brightness control directly into the panel driver.
