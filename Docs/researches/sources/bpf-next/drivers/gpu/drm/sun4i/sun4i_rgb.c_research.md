# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_rgb.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_rgb.c`
Purpose: RGB/TFT output wrapper similar to LVDS, but with a substantive `mode_valid` implementation that checks sync widths, horizontal/vertical limits, and pixel-clock tolerance against the TCON dot clock. Important symbols are `sun4i_rgb_mode_valid()`, `sun4i_rgb_init()`, and the panel/bridge-backed enable/disable helpers.
Dependencies/integration: used by TCON channel 0 when the attached endpoint is not LVDS; it relies on `tcon->dclk`, `drm_of_find_panel_or_bridge()`, and panel/bridge objects. Risks/study notes: bridge-backed outputs enforce a 0.5% clock tolerance via `clk_round_rate()`, panel-backed outputs skip that check entirely, and the TCON divider bounds are mutated during validation.
