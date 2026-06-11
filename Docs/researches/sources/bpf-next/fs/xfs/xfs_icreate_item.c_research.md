# Research: sources/bpf-next/fs/xfs/xfs_icreate_item.c

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_icreate_item.c`
- Purpose: defines the inode-create log item used to record logical inode chunk initialization for recovery.
- Important symbols/config: `xfs_icreate_log` creates and dirties an `xfs_icreate_item`; item ops are `xfs_icreate_item_size`, `xfs_icreate_item_format`, `xfs_icreate_item_release`; recovery hooks are `xlog_recover_icreate_reorder` and `xlog_recover_icreate_commit_pass2`.
- Dependencies/integration/risks: depends on the XFS log/CIL/recovery framework, inode geometry, buffer-cancel tracking, and `xfs_ialloc_inode_init`. This is on-disk log ABI-relevant code: pass2 validates AG number/block/count/length/inode size before replay, and conservatively skips replay if any cluster buffer in the chunk was cancelled.
