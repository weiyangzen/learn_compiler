# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_class_sysfs.c

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_class_sysfs.c`
- Purpose: creates per-engine-class sysfs controls for scheduler properties and companion `.defaults` read-only views.
- Important symbols/configuration: read/write attrs for `job_timeout_ms`, min/max, `timeslice_duration_us`, min/max, and `preempt_timeout_us`, min/max; `xe_hw_engine_timeout_in_range()` validates numeric bounds; `xe_hw_engine_class_sysfs_init()` builds `engines/<class>/` and `.defaults` kobjects.
- Dependencies/integration: operates on `xe_hw_engine_class_intf` shared by all engines in a class, uses runtime PM wrappers, DRM-managed cleanup, and kobject/sysfs primitives.
- Risks: setters use `WRITE_ONCE` only, so readers must tolerate lockless changes; bounds are enforced against current min/max and compile-time absolute min/max, so misordered admin writes can fail; special `ALLOW_ERROR_INJECTION` marks init path testable.
