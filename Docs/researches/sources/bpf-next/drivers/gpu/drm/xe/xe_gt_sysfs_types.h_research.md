# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sysfs_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sysfs_types.h`
- Purpose: defines the GT-specific wrapper object stored in sysfs.
- Important symbols: `struct kobj_gt { struct kobject base; struct xe_gt *gt; }`.
- Dependencies/integration: used by `kobj_to_gt()` and `xe_gt_sysfs_init()`.
- Risks/study notes: simple glue type.
