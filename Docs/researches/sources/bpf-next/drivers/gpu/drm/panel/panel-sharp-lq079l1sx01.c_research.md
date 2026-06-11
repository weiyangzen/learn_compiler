# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-lq079l1sx01.c

Source group: `group-001765-f4012022e965`
Grouped report: `Docs/researches/groups/group-001765-f4012022e965_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-lq079l1sx01.c`
- Purpose: dual-link MIPI-DSI DRM panel driver for the Sharp LQ079L1SX01, driving left and right DSI hosts in lockstep for a 1536x2048 panel.
- Important symbols: `sharp_supplies[]` bulk rail list (`avdd`, `vddio`, `vsp`, `vsn`); `struct sharp_panel` stores two DSI devices; `sharp_panel_prepare()` uses `mipi_dsi_dual_dcs_write_seq_multi()` to broadcast commands to both links.
- Control flow: `probe()` discovers the secondary host through graph endpoint 1, registers a secondary DSI device (`sharp-link1`), and attaches both links; `prepare()` enables all supplies, optionally resets, exits sleep on both links, sets brightness/power-save/control-display, then turns display on; `unprepare()` sends display-off/sleep to both, asserts reset, and disables rails.
- Dependencies/integration role: depends on OF graph topology, dual-DSI helpers, regulator bulk APIs, optional reset GPIO, backlight lookup through `drm_panel_of_backlight()`, and a DSI connector binding `sharp,lq079l1sx01`.
- Risks/study notes: `prepare()` ignores `dsi_ctx.accum_err` and always returns `0`, so command failures during bring-up are silently dropped; the `mode` field in `struct sharp_panel` is unused in visible code; correct DT graph wiring is mandatory because the second host is not optional in practice.
