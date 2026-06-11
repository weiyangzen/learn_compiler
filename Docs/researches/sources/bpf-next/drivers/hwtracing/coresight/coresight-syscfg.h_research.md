# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg.h

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg.h`
- Purpose: public/internal header for the syscfg manager subsystem.
- Important symbols: `enum cscfg_load_ops`, `struct cscfg_manager`, `struct cscfg_registered_csdev`, `enum cscfg_load_owner_type`, `struct cscfg_load_owner_info`, and the exported API prototypes for load/unload, registration, activation, and active-config queries.
- Dependencies: configfs/device/CoreSight core types and descriptor definitions from `coresight-config.h`.
- Integration role: defines the manager/device ownership model consumed by both syscfg core and interested device drivers.
- Risks: `owner_handle` is typeless `void *`; consumers must interpret it consistently with `type`.
- Study notes: `sysfs_active_config`/`sysfs_active_preset` in `struct cscfg_manager` show sysfs mode is intentionally single-selection globally.
