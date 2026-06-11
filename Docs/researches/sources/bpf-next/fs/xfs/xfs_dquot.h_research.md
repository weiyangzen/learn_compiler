# Research: sources/bpf-next/fs/xfs/xfs_dquot.h

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_dquot.h`
- Purpose: defines `struct xfs_dquot`, resource/threshold substructures, lock/completion helpers, and quota utility APIs.
- Important symbols: `struct xfs_dquot_res`, `struct xfs_dquot_pre`, `struct xfs_dquot`, `xfs_dqflock/xfs_dqfunlock`, `xfs_dquot_type`, `xfs_inode_dquot`, `xfs_dquot_is_enforced`, `xfs_dquot_lowsp`.
- Dependencies/configuration: assumes surrounding quota/log item types are defined elsewhere; inline helpers key off mount quota flags and inode attached dquot pointers.
- Integration role: shared contract for quota reservation logic, flushing, transaction hooks, and inode quota attachment.
- Study notes: `reserved` is “usage + reservation”, not just outstanding reservation; low-space prealloc thresholds are derived from hard/soft limits.
