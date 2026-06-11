# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/overlay-sysfs.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/overlay-sysfs.c`
- Purpose: sysfs interface for per-overlay assignment and geometry/state controls.
- Important symbols: handlers for `manager`, `position`, `output_size`, `enabled`, `global_alpha`, `pre_mult_alpha`, `zorder`; `overlay_sysfs_attrs`; `dss_overlay_kobj_init()/uninit()`.
- Dependencies: overlay methods (`get_overlay_info`, `set_overlay_info`, `enable/disable`, `set_manager/unset_manager`), manager `apply()`, DISPC runtime PM.
- Integration role: user-facing configuration surface for overlay routing and visible rectangle state.
- Risks: input parsing for `position`/`output_size` uses `simple_strtoul` and minimal delimiter validation; manager reattachment mutates hardware state mid-operation and depends on successful `apply()` after detach/attach.
- Study notes: capability-gated attributes (`global_alpha`, `pre_mult_alpha`, `zorder`) return `-ENODEV` when unsupported instead of silently ignoring.
