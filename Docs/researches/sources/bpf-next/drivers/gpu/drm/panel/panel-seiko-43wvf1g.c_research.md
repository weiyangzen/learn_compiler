# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-seiko-43wvf1g.c

Source group: `group-001765-f4012022e965`
Grouped report: `Docs/researches/groups/group-001765-f4012022e965_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-seiko-43wvf1g.c`
- Purpose: platform-panel driver for the Seiko 43WVF1G DPI panel, closer to `panel-simple` style than to smart DSI panels: fixed timing data, regulator sequencing, enable GPIO, and no controller command traffic.
- Important symbols: `struct seiko_panel_desc` holds modes/timings, bpc, size, and bus metadata; `struct seiko_panel` stores descriptor plus `dvdd`, `avdd`, and `enable_gpio`; `seiko_panel_get_fixed_modes()` converts descriptor timing/mode data into connector modes and fills `display_info`.
- Control flow: `prepare()` enables `dvdd`, waits 100 ms, enables `avdd`, then asserts the panel enable GPIO; `unprepare()` drops GPIO, disables `avdd`, waits 100 ms, then disables `dvdd`, matching datasheet-ordered power rails.
- Dependencies/integration role: platform driver matched by `sii,43wvf1g`; relies on regulators, optional enable GPIO, `drm_panel_of_backlight()`, display-timing/videomode helpers, and a DPI connector type.
- Risks/study notes: the driver assumes descriptor-provided timing data is authoritative and does not support runtime timing changes; regulator disable paths do not check return values; the `sii` compatible string is notable because the file is named Seiko, so DT integration should follow the match table, not the filename.
