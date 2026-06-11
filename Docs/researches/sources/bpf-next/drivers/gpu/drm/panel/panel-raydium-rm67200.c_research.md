# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm67200.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-raydium-rm67200.c`
- Purpose: DRM driver for RM67200-equipped DSI panels, with the visible implementation targeting the `wanchanglong,w552793baa` panel via a very large setup callback.
- Important symbols/config: `struct raydium_rm67200_panel_info` carries the full mode, regulator list, and a `panel_setup()` function pointer; `w552793baa_setup()` is the vendor init sequence factored as a callable helper.
- Dependencies/integration: Uses `devm_regulator_bulk_get_const()` from descriptor data, optional reset GPIO, DT backlight, and a static 4-lane RGB888 video-burst DSI configuration.
- Risks: `prepare()` ignores `mctx.accum_err` and always returns 0 after sending init/display-on commands, so command transport failures during bring-up may be lost. Unprepare assumes reset GPIO is present enough to assert high before rail-off, though it is optional.
- Study notes: This file is descriptor-driven like newer panel drivers: probe picks `panel_info` from match data, then generic panel hooks use it. The hard-coded setup table is enormous and likely tied to one exact module.
