# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-tdo-tl070wsh30.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-tdo-tl070wsh30.c`
- Purpose: straightforward DSI DRM panel driver for the TDO TL070WSH30 panel.
- Important symbols/configuration: `struct tdo_tl070wsh30_panel` contains one regulator, one reset GPIO, and the DSI link. Mode is fixed at 1024x600.
- Core behavior: `prepare()` enables power, pulses reset high then low, waits 200 ms, exits sleep, waits another 200 ms, then sets display on. `unprepare()` sends display-off, enters sleep, then disables the regulator.
- Dependencies/integration: MIPI DSI video burst + LPM, OF backlight support through `drm_panel_of_backlight()`, and fixed bpc/physical size exported in `get_modes()`.
- Integration role: minimal bring-up driver with very little custom controller programming beyond standard DCS state changes.
- Risks/study notes: no error cleanup on the second DCS failure path beyond regulator disable; no explicit reset reassert on unprepare; all timing is hard-coded and likely controller-sensitive.
