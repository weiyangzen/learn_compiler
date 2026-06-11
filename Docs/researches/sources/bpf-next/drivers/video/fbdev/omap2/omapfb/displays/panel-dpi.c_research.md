# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-dpi.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/panel-dpi.c`
Purpose: generic DT-described DPI panel driver for DSS.

Important symbols/configuration: parses `panel-timing` from OF using `of_get_display_timing()` plus `videomode_to_omap_video_timings()`; optional `enable_gpio`; ops just proxy connect/enable/disable/timing validation to an upstream DPI source while holding a local copy of `videomode`.

Dependencies/integration role: OF-only DSS display registration via `omapdss_register_display()`, using graph endpoint lookup for its source.

Risks: `data_lines` exists but is never populated from DT in visible code; panel behavior beyond GPIO enable is not modeled.

Study notes: this is the canonical simple panel in the newer stack: timings from DT, no bus-side command channel.
