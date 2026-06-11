# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sony-td4353-jdi.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sony-td4353-jdi.c`
- Purpose: MIPI DSI panel driver for Sony/JDI TD4353 panels used in Xperia devices.
- Important symbols/configuration: `struct sony_td4353_jdi` holds three supplies (`vddio`, `vsp`, `vsn`), separate panel/touch reset GPIOs, and a small `type` enum used to select the mode table. Only `TYPE_TAMA_60HZ` is currently implemented.
- Core behavior: `sony_td4353_jdi_on()` sends a short DCS-only sequence: address ranges, tear-on, pixel format, partial rows, exit sleep, then write-memory-start and display-on. `prepare()` enables regulators, delays, asserts both resets, and runs the on-sequence; `unprepare()` runs the inverse and disables power.
- Dependencies/integration: MIPI DSI only, backlight from DT via `drm_panel_of_backlight()`, `prepare_prev_first = true`, OF match table chooses the panel type.
- Integration role: relatively small “generated then hand-adjusted” driver compared with other panel files; mode calculation is inline in the `drm_display_mode` initializer.
- Risks/study notes: only one panel type exists despite the enum comment suggesting future expansion; reset handling treats touch and panel reset as coupled; there is no explicit `enable/disable`, so the whole panel state change is concentrated in prepare/unprepare.
