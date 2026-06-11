# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_freq.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_freq.c`
Purpose: exposes GT frequency management via sysfs on top of GuC SLPC / PCODE controls. Important symbols/config: `act_freq`, `cur_freq`, `rp0/rpa/rpe/rpn`, `min_freq`, `max_freq`, `power_profile` attributes, `dev_to_pc()`, and `xe_gt_freq_init()` creating `freq0`. Dependencies/integration: delegates all frequency semantics to `xe_guc_pc_*` helpers, uses runtime PM around live reads/writes, and chains into throttle initialization. Risks/study: raw user input is parsed directly to u32/string interfaces, behavior is skipped entirely when `skip_guc_pc` is set, and “requested” vs “actual” frequency split is important for interpretation.
