# Research: sources/bpf-next/fs/xfs/xfs_qm_syscalls.c

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_qm_syscalls.c`
- Purpose: syscall-facing quota operations: enable/disable enforcement, truncate quota files, set/get individual quota limits and iterate dquots.
- Important symbols: `xfs_qm_scall_quotaoff`, `xfs_qm_scall_quotaon`, `xfs_qm_scall_trunc_qfiles`, `xfs_qm_scall_setqlim`, `xfs_qm_scall_getquota`, `xfs_qm_scall_getquota_next`, plus helpers `xfs_setqlim_limits`, `xfs_setqlim_timer`, `xfs_qm_scall_getquota_fill_defaults`, `xfs_qm_scall_getquota_fill_qc`.
- Configuration/policy: accounting cannot actually be turned off anymore; `quotaon` only enables enforcement bits; default limits for missing dquots are surfaced to userspace when configured; timer fields are masked by `XFS_QC_MASK`.
- Dependencies: quota inode loading, transactions, dquot attach/join/logging, superblock sync, inodegc push, and `qc_dqblk` userspace quota structs.
- Integration role: translates syscall-level semantics into the in-core quota manager and on-disk superblock state, including id `0` as the default/root dquot control plane.
- Risks: some state changes are split between on-disk `sb_qflags` and in-core `m_qflags`, especially rootfs-like cases; error handling preserves existing behavior such as `-EEXIST` for already-off/on states.
- Study notes: `setqlim` is the main limit/timer mutation path; `getquota` vs `getquota_next` show the difference between exact lookup and scan/reporting.
