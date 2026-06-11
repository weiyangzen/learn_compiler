# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-leadtek-ltk050h3146w.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-leadtek-ltk050h3146w.c`
- Purpose: Multi-variant Leadtek 5-inch panel driver supporting `ltk050h3146w`, `ltk050h3146w-a2`, and `ltk050h3148w`.
- Important symbols: `ltk050h3146w_desc` packages per-panel `mode_flags`, `mode`, and an `init()` callback; variant init code exists both as explicit `mipi_dsi_dcs_write_seq_multi()` sequences and as paged command tables (`page1_cmds`, `page3_cmds`, `page4_cmds`) for the A2 revision.
- Configuration/integration: `probe()` selects `panel_desc` from DT match data, gets regulators `"vci"` and `"iovcc"`, optional `"reset"` GPIO, and attaches as a DSI panel with per-variant mode flags; modes are all 720x1280 but with different porch/clock details.
- Runtime flow: `prepare()` enables both supplies, pulses reset, runs the variant init callback through `mipi_dsi_multi_context`, exits sleep, waits 120 ms, and sets display on; `unprepare()` uses `_multi` helpers for display-off/sleep-in and disables both rails.
- Risks: comments already flag uncertainty in vendor data, e.g. repeated page-1 selection and a vendor call to `set_tear_on` “without param”; reset GPIO is optional but then dereferenced without a guard.
- Study notes: this file is useful for comparing three implementation styles inside one driver: hard-coded DCS sequence, paged register-table programming, and descriptor-selected DSI mode configuration.
