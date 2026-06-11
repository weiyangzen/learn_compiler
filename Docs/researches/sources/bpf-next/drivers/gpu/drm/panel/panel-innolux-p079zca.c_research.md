# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-innolux-p079zca.c

Source group: `group-001761-f0bfc4c48481`
Grouped report: `Docs/researches/groups/group-001761-f0bfc4c48481_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-innolux-p079zca.c`
- Purpose: DRM MIPI-DSI panel driver covering two Innolux panels: `p079zca` and `p097pfg`.
- Important symbols: `struct panel_desc` holds one mode, size, bpc, DSI flags/format/lanes, supply list, optional init callback, and shutdown timing delays; `struct innolux_panel` owns a bulk-regulator array and optional enable GPIO.
- Configuration/data: `innolux_p079zca_panel_desc` is simple and only needs one `"power"` rail; `innolux_p097pfg_panel_desc` uses `"avdd"`/`"avee"` and a very large vendor init sequence in `innolux_p097pfg_init()`. The `innolux_panel_switch_page()` macro shows this controller uses a page-switch command prefix `0xf0 0x55 0xaa 0x52 0x08`.
- Dependencies/integration: uses DSI generic writes rather than mostly DCS for the complex panel; the helper `innolux_panel_write_multi()` intentionally injects a `NOP` after every write because the panel otherwise “sometimes didn’t appear to pick up the command sequence.” Probe allocates bulk regulators from descriptor-supplied names and attaches via DSI.
- Risks/study notes: this file explicitly documents that `p097pfg` init came from a register dump, so values are operational rather than semantically decoded. The timing/power sequencing is descriptor-driven and cleaner than hardcoded sleeps elsewhere. No orientation handling is present in the visible code.
