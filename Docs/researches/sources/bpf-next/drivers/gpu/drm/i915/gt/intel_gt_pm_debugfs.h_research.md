# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_debugfs.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_pm_debugfs.h`
- Purpose: declaration header for GT PM debugfs registration and reusable helper entry points.
- Important symbols: `intel_gt_pm_debugfs_register()`, `intel_gt_pm_frequency_dump()`, `intel_gt_pm_debugfs_forcewake_user_open/release()`.
- Dependencies/integration: used by upper-level non-GT interfaces and GT debugfs aggregator.
- Risks/study notes: exposes debugfs user-forcewake helpers beyond this file.
