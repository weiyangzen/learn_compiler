# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs_pm.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs_pm.h`
- Purpose: declaration header for GT PM sysfs initialization.
- Important symbols: `intel_gt_sysfs_pm_init()`.
- Dependencies/integration: called from GT sysfs registration for both parent and `gtN` kobjects.
- Risks/study notes: header name comment says `SYSFS_RC6_H`, which is just a stale trailer comment, not behavior.
