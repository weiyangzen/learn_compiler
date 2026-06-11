# Research: sources/bpf-next/drivers/target/target_core_stat.c

Source group: `group-003359-18fea4d1870a`
Grouped report: `Docs/researches/groups/group-003359-18fea4d1870a_research.md`

## `sources/bpf-next/drivers/target/target_core_stat.c`
- Purpose: exposes target-core statistics through ConfigFS groups and read-only attributes for devices, target devices, logical units, ports, transports, authorized initiators, and attached initiator ports.
- Important symbols/configuration:
  - Group setup entry points: `target_stat_setup_dev_default_groups()`, `target_stat_setup_port_default_groups()`, `target_stat_setup_mappedlun_default_groups()`.
  - Object resolvers: `to_stat_dev()`, `to_stat_port()`, `auth_to_lacl()`, `iport_to_lacl()`.
  - Macro-generated per-CPU counters: `per_cpu_stat_snprintf`, `lu_show_per_cpu_stat`, `tgt_port_show_per_cpu_stat`, `auth_show_per_cpu_stat`.
  - Several MIB-like constants are hardcoded: `SCSI_LU_INDEX`, `LU_COUNT`, `INITIAL_JIFFIES`.
- Dependencies:
  - ConfigFS attribute/type machinery (`CONFIGFS_ATTR_RO`, `config_group_init_type_name`, `configfs_add_default_group`).
  - Per-CPU stats embedded in `se_device`, `se_lun`, and `se_dev_entry`.
  - RCU lookups for `lun->lun_se_dev` and `target_nacl_find_deve()`, plus `nacl_sess_lock` for session-derived fields.
- Integration role: read-only observability layer over existing target-core objects. It does not mutate device/session state; it formats counters, identifiers, and status strings into ConfigFS-visible files.
- Risks:
  - Many values are placeholders or fixed conventions (`FIXME` fields, `LU_COUNT == 1`, some row-status strings), so consumers should not over-assume standards completeness.
  - Mixed locking styles matter: some fields are protected by RCU, some by spinlocks, some are read locklessly from atomics/per-CPU areas.
  - String composition uses target/fabric identifiers directly; format stability is an interface concern.
- Study notes:
  - The file is mostly repetitive accessors; focus on the three setup functions and the per-CPU-stat macros first.
  - The most informative attributes are command/data counters and the mappings from ConfigFS groups to core objects.
