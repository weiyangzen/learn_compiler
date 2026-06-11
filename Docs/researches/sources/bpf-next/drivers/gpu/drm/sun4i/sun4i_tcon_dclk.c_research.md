# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon_dclk.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon_dclk.c`
Purpose: custom clock for TCON0 pixel output, with enable/gate, divider rate control, and 120-degree phase programming via TCON registers. Key logic is `sun4i_dclk_determine_rate()` bounded by `tcon->dclk_min_div/max_div`, plus `sun4i_dclk_get/set_phase()`.
Dependencies/integration: created during TCON bind for channel-0-capable hardware and then used by RGB/LVDS/DSI mode setup and RGB validation. Risks/study notes: `set_rate` writes `parent_rate / rate` directly, so correctness depends on `determine_rate()` choosing an exact or near-exact divider beforehand; phase support is coarse and register-backed, not abstracted per output type.
