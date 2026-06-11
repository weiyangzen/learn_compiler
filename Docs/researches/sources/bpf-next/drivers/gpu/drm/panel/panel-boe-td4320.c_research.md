# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-boe-td4320.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-td4320.c`
- Purpose: generated MIPI DSI panel driver for BOE TD4320 1080x2340 video-mode panel.
- Important symbols: constant supply list (`iovcc`, `vsn`, `vsp`), `boe_td4320_on()/off()` sequences, fixed mode via `drm_connector_helper_get_modes_fixed()`.
- Dependencies: regulator bulk const helpers, reset GPIO, MIPI DSI multi-context helpers, optional backlight via DT.
- Integration role: straightforward modern DSI panel driver using fixed timings, bulk-managed rails, and `prepare_prev_first`.
- Risks: generated command tables are opaque and unvalidated; off sequence switches out of LPM and sleeps fixed intervals, so timing sensitivity is encoded but not explained.
- Study notes: a good minimal example of recent generated DSI-panel style in DRM.
