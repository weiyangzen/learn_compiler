# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3fa7.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e3fa7.c`
- Purpose: generated-style Samsung S6E3FA7 DSI panel driver with reset-only power control and DCS backlight. It resets, exits sleep, enables TE, writes a short vendor register block, and exposes one 1080x2220 mode.
- Important symbols/config: `s6e3fa7_panel_on()` uses `mipi_dsi_multi_context` and a locked vendor write to `0xf4`; backlight functions use `mipi_dsi_dcs_set/get_display_brightness_large()`; probe configures 4-lane RGB888 video burst with non-continuous clock and LPM, plus an always-created raw backlight.
- Dependencies/integration/risks: no regulators are modeled, so the driver assumes rails are handled elsewhere. `unprepare()` only asserts reset, while `disable()` sends display-off/sleep-in. That split is fine if the panel core calls both in order, but it means reset-only cleanup on some failure paths.
