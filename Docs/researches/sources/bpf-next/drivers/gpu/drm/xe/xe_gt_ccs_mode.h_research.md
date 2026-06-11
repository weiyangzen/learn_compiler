# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_ccs_mode.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_ccs_mode.h`
Purpose: small API/header for CCS-mode support. Important symbols: `xe_gt_apply_ccs_mode()`, `xe_gt_ccs_mode_sysfs_init()`, `xe_gt_ccs_mode_enabled()`. Dependencies/integration: used during GT init and reset restart. Risks/study: enablement predicate is purely “more than one compute engine exists.”
