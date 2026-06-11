# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sysfs.c

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sysfs.c`
- Purpose: creates a per-GT sysfs kobject under the parent tile sysfs node and registers managed teardown.
- Important symbols: custom `kobj_type`, `struct kobj_gt` allocation/init, `xe_gt_sysfs_init()`.
- Dependencies/integration: ties GT objects into sysfs hierarchy for later feature groups like throttle.
- Risks: lifetime relies on `devm_add_action_or_reset` plus `kobject_put`; failure path correctly drops partially added kobject.
- Study notes: minimal infrastructure file; its main value is enabling GT-specific sysfs group attachment.
