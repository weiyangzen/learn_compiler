# Research: sources/bpf-next/drivers/edac/edac_device.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/edac_device.c`
- Purpose and integration: core implementation of the generic `edac_device` API for non-memory EDAC entities such as caches or fabrics; it handles allocation, global registration, sysfs hookup, polling workqueues, error counters, and newer feature-device registration.
- Important symbols and dependencies: global `edac_device_list` protected by `device_ctls_mutex` plus RCU-safe deletion; `edac_device_alloc_ctl_info()` builds controller/instance/block topology and registers the root kobject; `edac_device_add_device()` creates sysfs and starts polling if `edac_check` exists; `edac_device_handle_ce_count()` / `edac_device_handle_ue_count()` update per-block/per-instance/global counters and logging; `edac_dev_register()` constructs a feature device with scrub/ECS/mem-repair attribute groups. Depends on `edac_device_sysfs.c`, `edac_module.h`, and descriptor helpers from scrub/ECS/mem-repair code.
- Risks and study notes: legacy add/remove APIs return `0` or `1` instead of negative errno on failure, so callers must use the EDAC-specific convention; `edac_dev_register()` requires feature instances to appear in order (`scrub_cnt == ras_features->instance`, same for mem-repair), which is an implicit contract visible only in this parser.
