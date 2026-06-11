# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-leadtek-ltk500hd1829.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-leadtek-ltk500hd1829.c`
- Purpose: Descriptor-driven MIPI-DSI driver for `leadtek,ltk500hd1829` and `leadtek,ltk101b4029w`.
- Important symbols: `ltk500hd1829_desc` selects a `drm_display_mode` plus a flat `init` table of `cmd/data` pairs; `ltk500hd1829_prepare()` replays that table with `mipi_dsi_generic_write()`.
- Configuration/integration: uses regulators `"vcc"` and `"iovcc"`, optional `"reset"` GPIO, external backlight via `drm_panel_of_backlight()`, and fixed 4-lane RGB888 video burst/LPM/no-EOT DSI settings for all variants.
- Runtime flow: `prepare()` enables rails, performs a short reset pulse, writes all init commands, exits sleep, waits 120 ms, and sends display-on; `unprepare()` sends display-off, sleep-in, waits, then disables supplies.
- Risks: vendor init tables are opaque and encode most controller behavior; reset is optional but used unconditionally afterward; per-panel descriptors only vary timing/init table, not link flags, so any future variant needing different DSI transport would require more struct fields.
- Study notes: the file is a smaller, older-style sibling of `panel-leadtek-ltk050h3146w.c`, with less abstraction and no multi-context batching.
