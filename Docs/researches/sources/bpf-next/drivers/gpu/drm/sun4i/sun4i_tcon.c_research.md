# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon.c

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon.c`
Purpose: core timing-controller driver for multiple Allwinner generations, covering component bind/probe, DT graph to engine matching, clock/reset/regmap/IRQ setup, vblank delivery, mux programming, and per-encoder mode programming for RGB, LVDS, HDMI/TVDAC, and DSI CPU-interface output. Important symbols include `sun4i_tcon_mode_set()`, `sun4i_tcon_set_status()`, `sun4i_tcon_handler()`, `sun4i_tcon_find_engine()`, and the large `sun4i_tcon_quirks`/`of_device_id` tables.
Dependencies/integration: this is the hub between the engine/CRTC side and output drivers (`sun4i_rgb`, `sun4i_lvds`, `sun6i_mipi_dsi`, HDMI/TV encoders) and relies heavily on connector display info for dithering, pixel depth, and bus polarity. Risks/study notes: several paths use undocumented magic constants and timing formulas; DT matching supports both corrected and legacy graph layouts, which is powerful but fragile; LVDS availability is gated by optional reset/clock properties and can be disabled purely by DT omissions.
