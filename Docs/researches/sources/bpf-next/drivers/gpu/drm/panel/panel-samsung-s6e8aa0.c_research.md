# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e8aa0.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e8aa0.c`
- Purpose: full Samsung S6E8AA0 AMOLED DSI panel driver with variant-aware gamma tables, panel ID/version probing, DT-provided timings, orientation-dependent panel condition programming, and software brightness selection across 25 gamma levels.
- Important symbols/config: `struct s6e8aa0_variant` maps panel version to gamma tables; three large gamma table families (`v32`, `v96`, `v142`) plus helper routines for panel condition, source/pentile/power/ELVSS control; `s6e8aa0_read_mtp_id()` reads `0xd1` after setting return packet size and chooses a variant; DT parsing pulls delays, dimensions, and `flip-horizontal`/`flip-vertical`.
- Dependencies/integration/risks: integrates through 4-lane RGB888 video-burst DSI with auto-vertical mode, two regulators, reset GPIO, and a fixed-brightness panel policy internal to the driver rather than a backlight device. The study focus is the version split and how panel orientation feeds into low-level control bytes in `panel_cond_set_v142()`. Risks are mostly around opaque vendor tables and the fact that panel version mismatches are fatal.
