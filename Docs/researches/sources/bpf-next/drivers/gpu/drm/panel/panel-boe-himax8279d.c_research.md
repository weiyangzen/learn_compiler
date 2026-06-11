# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-boe-himax8279d.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-himax8279d.c`
- Purpose: MIPI DSI panel driver for BOE Himax8279d panels, with separate 8-inch and 10-inch init command tables.
- Important symbols: `struct panel_desc` captures mode, bus, lane count, and vendor command list; `send_mipi_cmds()` iterates `struct panel_cmd { cmd, data }`; two huge `on_cmds` arrays select hardware tuning by OF match.
- Dependencies: three control GPIOs (`enable`, `pp33`, `pp18`), DRM panel core, MIPI DSI DCS APIs, no regulator framework use here.
- Integration role: provides fixed timing + bring-up sequencing for two closely related panels, attaching as a DSI connector and using OF backlight.
- Risks: command encoding is limited to single-byte command + single-byte payload, so the driver cannot express more complex packets without format changes; power control is GPIO-only, which assumes board regulators are handled elsewhere.
- Study notes: the panel-desc pattern here is reusable when multiple variants share code but differ in command tables and physical size.
