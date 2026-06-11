# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fg.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fg.c`
- Purpose: frame generator driver for timing generation, display mode programming, scanout counters, clock programming, and status polling.
- Important symbols: timing register macros, `dc_fg_cfg_videomode()`, `dc_fg_enable/disable()`, `dc_fg_get_frame_index()`, `dc_fg_wait_for_secondary_syncup()`, `dc_fg_check_clock()`, `dc_fg_init()`.
- Dependencies: regmap, display clock, DRM mode structures, component framework.
- Integration role: produces the display timing and combines primary/secondary streams for each output.
- Risks: clock validation requires exact `clk_round_rate()` equality; mode programming assumes no scaling between mode values and hardware fields beyond `-1` adjustments.
- Study notes: normal display mode is “secondary on top” and panic mode is constant green, which aligns with the safety-stream design.
