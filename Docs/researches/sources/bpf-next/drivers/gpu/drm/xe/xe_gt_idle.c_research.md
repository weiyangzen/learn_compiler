# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_idle.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_idle.c`
Purpose: implements GT idle/power-gating management, RC6/C6 helpers, residency accounting, sysfs exposure, and debug printing. Important symbols/config: `xe_gt_idle_init()`, `xe_gt_idle_enable_pg()/disable_pg()`, `xe_gt_idle_enable_c6()/disable_c6()`, `xe_gt_idle_residency_msec()`, `xe_gt_idle_pg_print()`, `gtidle` sysfs attrs, and the residency wrap-handling logic in `get_residency_ms()`. Dependencies/integration: mixes GuC PC callbacks with direct MMIO power-gate registers, runtime PM, forcewake, engine masks, and platform WA filtering. Risks/study: residency extension assumes reads occur often enough to avoid multiple counter wraps, VF/PVC/platform exclusions are hardcoded, and power-gate enable bits are synthesized from engine inventory and platform quirks.
