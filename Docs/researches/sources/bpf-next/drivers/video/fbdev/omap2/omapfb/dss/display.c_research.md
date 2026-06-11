# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/display.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/display.c`
Purpose: Display registry and common helper layer for OMAP DSS devices.

Important symbols/configuration: Provides default callbacks (`omapdss_default_get_resolution`, `...get_recommended_bpp`, `...get_timings`), global display power management helpers (`dss_suspend_all_devices`, `dss_resume_all_devices`, `dss_disable_all_devices`), and registration/list management (`omapdss_register_display`, `omapdss_unregister_display`, `omap_dss_get_next_device`, `omap_dss_find_device`). `omapdss_register_display()` assigns a `displayN` alias, optionally reads the DT `label`, and fills missing default driver methods. The file also converts between `videomode` and `omap_video_timings`.

Dependencies: Uses the global display list, module/device reference counting, OF alias/label APIs, and DSS driver/device abstractions.

Integration role: Central registry for all display endpoints seen by DSS. Other code uses this list for sysfs creation, suspend/resume walks, and device discovery by graph or policy.

Risks: Registration assumes a consistent DT/non-DT environment and monotonically increments `disp_num_counter` for alias fallback. Suspend/resume helpers trust driver callbacks and only track a boolean `activate_after_resume`, so partial failures are not modeled here.

Study notes: This is the lifecycle glue around `struct omap_dss_device`. Read it early to understand how panel/output drivers become visible to the rest of DSS and to userspace.
