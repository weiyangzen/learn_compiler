# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs.h`
- Purpose: declarations and small helpers for GT sysfs support.
- Important symbols: `is_object_gt()`, `kobj_to_gt()`, `intel_gt_sysfs_get_drvdata()`, register/unregister declarations.
- Dependencies/integration: used throughout sysfs PM code to route object ownership.
- Risks/study notes: `kobj_to_gt()` assumes `struct intel_gt` embeds `sysfs_gt`.
