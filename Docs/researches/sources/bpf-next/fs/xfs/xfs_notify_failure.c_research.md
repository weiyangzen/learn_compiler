# Research: sources/bpf-next/fs/xfs/xfs_notify_failure.c

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_notify_failure.c`
Purpose: DAX media-failure notification handling for XFS data/log/rt devices.

Important symbols/configuration:
- Range translation helpers: `xfs_dax_translate_range`, `xfs_failure_pgoff`, `xfs_failure_pgcnt`.
- `xfs_dax_failure_fn` walks rmap owners, kills DAX mappings/process access, invalidates pages for pre-remove, and reports data loss to VFS.
- `xfs_dax_notify_logdev_failure` treats log-device failures as fatal corruption unless in pre-remove mode.
- `xfs_dax_notify_dev_failure` freezes the fs for pre-remove, queries rmapbt/rtrmapbt over the failed range, notifies affected mappings, and may force shutdown.
- Entry hook: `xfs_dax_notify_failure`; exported ops instance at file end.

Dependencies/integration:
- Depends on DAX holder callbacks, VFS freeze/thaw, memory-failure helpers, rmap/rtrmap btrees, inode lookup, health monitor reporting, and shutdown machinery.
- Requires rmapbt support for data/rt owner attribution.

Risks:
- Failure handling intentionally continues through some errors to maximize notification coverage, then may shut the fs down.
- Pre-remove and “hard failure” semantics differ significantly.
- Range/device translation must be exact; off-by-one bugs would misreport or miss affected extents.

Study notes:
- The core pattern is: translate physical range -> locate owners through rmap -> notify/kill/invalidate -> possibly freeze/shutdown.
- Metadata owners in a failed range are treated as shutdown-worthy unless this is a pre-remove path.
