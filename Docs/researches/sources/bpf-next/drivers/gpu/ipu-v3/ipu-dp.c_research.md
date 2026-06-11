# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-dp.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-dp.c`
- Display Processor/compositor control: flow allocation, foreground/background enable, global alpha, foreground window position, and DP-side CSC programming.
- Main symbols are `ipu_dp_setup_channel()`, `ipu_dp_csc_init()`, `ipu_dp_enable_channel()/disable_channel()`, `ipu_dp_set_global_alpha()`, and `ipu_dp_set_window_pos()`. CSC placement depends on whether FG/BG input colorspaces match the output colorspace.
- It integrates with `ipu_srm_dp_update()` from `ipu-common.c` and uses DRM color-encoding/range enums. Risks/study notes: the `range` parameter is passed through but not used in the visible CSC table selection; `ipu_dp_get()/put()` do not use locking around `in_use`; CSC routing assumes callers update foreground/background state coherently.
