# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_class_sysfs.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_class_sysfs.h`
- Purpose: declarations and kobject wrapper type for engine-class sysfs.
- Important symbols/configuration: `struct kobj_eclass` ties a `kobject` to `xe_hw_engine_class_intf` and `xe_device`; inline `kobj_to_eclass()` / `kobj_to_xe()`.
- Dependencies/integration: backing type for custom sysfs ops in `xe_hw_engine_class_sysfs.c`.
- Study notes: helper casts are essential because show/store callbacks operate on generic `kobject`.
