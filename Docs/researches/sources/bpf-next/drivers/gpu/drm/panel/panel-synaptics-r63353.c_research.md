# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-synaptics-r63353.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-synaptics-r63353.c`
- Purpose: DSI DRM panel driver for Synaptics R63353-based panels, currently only describing Sharp LS068B3SX02.
- Important symbols/configuration: initialization is encoded as small `struct r63353_instr` arrays using `R63353_INSTR(...)`. `struct r63353_desc` supplies the init array, mode, physical size, and a human-readable name.
- Core behavior: `r63353_panel_power_on()` enables `avdd` then `dvdd`, waits large stabilization intervals, and releases reset. `r63353_panel_activate()` soft-resets, oddly sends `ENTER_SLEEP_MODE`, writes the init command list, then exits sleep and turns display on.
- Dependencies/integration: MIPI DSI video mode with `VIDEO_HSE`, `VIDEO_SYNC_PULSE`, `NO_EOT_PACKET`, `LPM`, connector bus format set to `RGB888_1X24`, backlight from DT, and shutdown hook that unprepares the panel.
- Integration role: descriptor-driven, but only one descriptor is present.
- Risks/study notes: the activation sequence’s explicit `ENTER_SLEEP_MODE` before init is unusual and worth comparing against vendor requirements; error handling is clean but initialization flexibility is limited because the descriptor only carries a flat instruction stream.
