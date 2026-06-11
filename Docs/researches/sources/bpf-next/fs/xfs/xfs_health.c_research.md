# Research: sources/bpf-next/fs/xfs/xfs_health.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_health.c`
- Implements health/sickness tracking for filesystem-wide, per-group, and per-inode metadata; it also translates internal sick bits to ioctl-visible geometry/bulkstat flags and emits shutdown/unmount warnings.
- Important APIs are `xfs_*_mark_sick/corrupt/healthy`, `xfs_*_measure_sickness`, `xfs_health_unmount`, and the mask translators such as `xfs_healthmon_fs_mask` and `xfs_bulkstat_health`. Dependencies include `fserror_report_*`, health monitor reporting, AG/rtgroup iteration, and tracepoints.
- Risks are mostly semantic: callers must use the right mask domain (fs/ag/rtgroup/inode), secondary sickness bits are auto-cleared based on primary state, and unmount special-cases `XFS_SICK_FS_COUNTERS` to avoid forcing administrators into dirty-log repair workflows. Study note: this file is the state-machine layer for “known bad / checked / healed” metadata reporting.
