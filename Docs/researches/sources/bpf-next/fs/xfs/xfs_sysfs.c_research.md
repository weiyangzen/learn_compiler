# Research: sources/bpf-next/fs/xfs/xfs_sysfs.c

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_sysfs.c`
- Purpose: builds XFS sysfs objects and attributes for global debug knobs, statistics, log state, per-mount error handling policy, and zoned filesystem controls.
- Important symbols/configuration:
  - Generic plumbing: `struct xfs_sysfs_attr`, `xfs_sysfs_object_show/store`, `xfs_sysfs_ops`.
  - Debug attrs under `DEBUG`: `bug_on_assert`, `log_recovery_delay`, `mount_delay`, `always_cow`, `pwork_threads`, `larp`, `bload_leaf_slack`, `bload_node_slack`.
  - Stats attrs: `stats_show()` delegates to `xfs_stats_format()`, `stats_clear_store()` calls `xfs_stats_clearall()`.
  - Log attrs: `log_head_lsn`, `log_tail_lsn`, `reserve_grant_head_bytes`, `write_grant_head_bytes`.
  - Error policy attrs: `max_retries`, `retry_timeout_seconds`, `fail_at_unmount`; initialization via `xfs_error_sysfs_init_class()` and `xfs_error_meta_init[]`.
  - Zoned attrs: `max_open_zones`, `nr_open_zones`, `zonegc_low_space`.
- Dependencies: relies on `xfs_sysfs.h` helpers, `xfsstats`, `struct xlog`, `struct xfs_mount`, zone-management code, and XFS error configuration enums/constants.
- Integration role: this is the user-facing sysfs control/reporting layer used by global module setup (`xfs_super.c`) and per-mount setup/teardown (`xfs_mount_sysfs_init/del`).
- Risks:
  - Sysfs hierarchy teardown must mirror setup exactly; `xfs_mount_sysfs_del()` manually walks nested error cfg objects.
  - Some show helpers use `snprintf` while others use `sysfs_emit`; style is mixed, though behavior is still conventional.
  - `max_open_zones_show()` subtracts `XFS_OPEN_GC_ZONES`, so visible capacity intentionally differs from internal accounting.
- Study notes:
  - The error-policy tree is structured as `.../error/metadata/<errno>/...`; `xfs_error_get_cfg()` maps runtime errno values back into this sysfs-configured policy table.
  - `xfs_mp_ktype` currently has no mount-root attributes of its own; it mainly serves as a directory anchor.
