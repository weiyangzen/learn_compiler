# Research: sources/bpf-next/fs/xfs/xfs_quotaops.c

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_quotaops.c`
- Purpose: XFS implementation of `quotactl_ops`, bridging generic Linux quota control calls to XFS quota-manager syscalls.
- Important symbols: `xfs_fs_get_quota_state`, `xfs_fs_set_info`, `xfs_quota_enable`, `xfs_quota_disable`, `xfs_fs_rm_xquota`, `xfs_fs_get_dqblk`, `xfs_fs_get_nextdqblk`, `xfs_fs_set_dqblk`, `xfs_quotactl_operations`.
- Configuration/policy: maps Linux `FS_QUOTA_*` flags and `USRQUOTA/GRPQUOTA/PRJQUOTA` types to XFS-specific flags/types; `set_info` only accepts timer fields via `XFS_QC_SETINFO_MASK`.
- Dependencies: depends directly on `xfs_qm_scall_*` functions and generic quota core structs (`qc_state`, `qc_info`, `qc_dqblk`, `kqid`).
- Integration role: this is the narrow VFS-facing entry layer; it contains very little policy beyond read-only / quota-enabled checks and type/flag translation.
- Risks: state reporting reads live `m_quotainfo` contents and reloads quota inodes; failures there propagate to userspace even when quotas are otherwise enabled.
- Study notes: use this file to see the public control surface; all substantive behavior is delegated into `xfs_qm_syscalls.c` and `xfs_qm.c`.
