# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs.c`
Purpose/role: main `qat/` sysfs group for device state, enabled services, PM idle toggle, ring-pair-to-service lookup, ring-pair count, and auto-reset policy. Important symbols: `state_show/store()`, `cfg_services_show/store()`, `pm_idle_enabled_show/store()`, `rp2srv_show/store()`, `num_rps_show()`, `auto_reset_show/store()`, and `adf_sysfs_init()`.
Dependencies/integration: bridges user-space sysfs controls to core lifecycle/configuration helpers and hardware service mapping. Risks/study notes: many settings require the device to be down, `cfg_services_store()` recomputes capabilities after config changes, and `rp2srv` depends on a mutable selected ring number protected by `accel_dev->sysfs.lock`.
