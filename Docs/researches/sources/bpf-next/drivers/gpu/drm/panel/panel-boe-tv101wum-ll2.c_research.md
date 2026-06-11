# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-boe-tv101wum-ll2.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-tv101wum-ll2.c`
- Purpose: generated MIPI DSI panel driver for BOE TV101WUM-LL2 1200x1920 panel.
- Important symbols: two-supply bulk list (`vsp`, `vsn`), reset pulse train, `boe_tv101wum_ll2_on()/off()` command sequences, fixed mode helper.
- Dependencies: regulator bulk const helpers, reset GPIO, MIPI DSI helpers, OF backlight.
- Integration role: another fixed-function DSI panel driver; configures 4 lanes, RGB888, video burst + HSE, and uses `prepare_prev_first`.
- Risks: no explicit `display_info.bpc` assignment, relying on default DRM behavior as noted in comment; error handling in `unprepare()` ignores DSI failures and forcibly powers down, which is practical but can hide panel-state issues.
- Study notes: the command sequence mixes DCS and generic writes and toggles LPM on/off around on/off flows, mirroring common mobile panel expectations.
