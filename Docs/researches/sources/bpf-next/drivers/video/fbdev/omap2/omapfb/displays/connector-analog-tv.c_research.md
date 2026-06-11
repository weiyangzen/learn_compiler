# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-analog-tv.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-analog-tv.c`
Purpose: OF-only analog TV connector wrapper that exposes a DSS display endpoint backed by an upstream VENC/ATV source.

Important symbols/configuration: `panel_drv_data` stores downstream `dssdev`, upstream `in`, current timings, and optional legacy polarity flag; default timings are PAL-like interlaced `tvc_pal_timings`; ops proxy `connect`, `enable`, `set_timings`, `get/set_wss`, and timing validation to `in->ops.atv`.

Dependencies/integration role: uses `omapfb_dss.h` display model, `omapdss_of_find_source_for_first_ep()`, and `omapdss_register_display()`. It registers a sink display, not an output bridge.

Risks: non-DT path immediately returns `-ENODEV`, but `tvc_enable()` still contains a legacy non-OF branch; timing defaults are fixed to PAL unless changed later.

Study notes: this file is mostly a pass-through adapter that materializes a connector in the DSS graph.
