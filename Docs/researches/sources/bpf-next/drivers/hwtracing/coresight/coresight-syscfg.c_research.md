# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg.c`
- Purpose: central manager for dynamically loading, activating, exposing, and unloading CoreSight feature/config descriptor sets and binding them to registered CoreSight devices.
- Important symbols: global manager `cscfg_mgr` under `cscfg_mutex`; descriptor/device binding helpers (`cscfg_add_csdev_cfg`, `cscfg_load_feat_csdev`, `cscfg_add_feat_to_csdevs`, `cscfg_add_cfg_to_csdevs`); load/unload orchestration (`cscfg_load_config_sets`, `cscfg_unload_config_sets`); device registration (`cscfg_register_csdev`, `cscfg_unregister_csdev`); activation APIs (`cscfg_activate_config`, `cscfg_deactivate_config`, `cscfg_config_sysfs_activate`); device-side programming hooks (`cscfg_csdev_enable_active_config`, `cscfg_csdev_disable_active_config`); and manager lifecycle (`cscfg_init`, `cscfg_exit`).
- Dependencies: `coresight-config.h` descriptor types and programming helpers (`cscfg_reset_feat`, `cscfg_csdev_enable_config`, `cscfg_csdev_disable_config`), ETM perf symlink helpers, configfs frontend, and generic kernel lists/atomics/device model.
- Integration role: this is the policy/control plane. It keeps global descriptor lists, pushes matching features into devices when either side appears, tracks load ownership for safe reverse-order unloading, and coordinates “active configuration” state for sysfs and perf.
- Risks: multiple lifetimes overlap (`devm` csdev allocations, configfs objects, external descriptor owners); unload ordering is strict and enforced by a custom owner stack; config activation relies on `event_ea->var` as the hash key, so descriptor setup elsewhere must be correct.
- Study notes: there are two distinct refcount domains: `sys_active_cnt` blocks edits/unloads globally, while each `config_desc->active_cnt` pins the owning module while that specific configuration is active.
