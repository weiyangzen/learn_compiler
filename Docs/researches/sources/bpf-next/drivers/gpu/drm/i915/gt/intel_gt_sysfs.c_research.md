# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_sysfs.c`
- Purpose: creates GT kobjects and base sysfs structure, including `id` and `.defaults`, while preserving legacy placement for GT0 attributes.
- Important symbols: `is_object_gt()`, `intel_gt_sysfs_get_drvdata()`, `intel_gt_sysfs_register()`, `intel_gt_sysfs_unregister()`, `attr_id`, `kobj_gt_type`.
- Dependencies/integration: bridges DRM minor/device kobjects with GT-specific kobjects and delegates PM-related sysfs population to `intel_gt_sysfs_pm_init()`.
- Risks/study notes: attribute dispatch must distinguish parent-device vs `gtN/` object to recover correct private data; GT0 duplicates legacy parent-level PM attributes for ABI compatibility.
