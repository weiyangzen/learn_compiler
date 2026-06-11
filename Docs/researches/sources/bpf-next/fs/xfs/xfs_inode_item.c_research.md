# Research: sources/bpf-next/fs/xfs/xfs_inode_item.c

Source group: `group-003702-44c0f28cc1f0`
Grouped report: `Docs/researches/groups/group-003702-44c0f28cc1f0_research.md`

## `sources/bpf-next/fs/xfs/xfs_inode_item.c`
- Purpose: implements the inode log item state machine: precommit preparation, CIL formatting, pin/unpin tracking, AIL pushing, buffer-IO completion, and flush abort/shutdown cleanup.
- Important symbols/config: `xfs_inode_item_precommit`, `xfs_inode_item_size`, `xfs_inode_item_format`, `xfs_inode_item_pin`, `xfs_inode_item_unpin`, `xfs_inode_item_push`, `xfs_inode_item_committed`, `xfs_inode_item_committing`, `xfs_buf_inode_iodone`, `xfs_iflush_abort`, `xfs_iflush_shutdown_abort`, and `xfs_inode_item_format_convert`.
- Dependencies/integration/risks: tightly integrated with the log/CIL/AIL, inode buffer attachment, and on-disk inode/log-dinode formats. This is ABI-sensitive code for journal replay and fsync semantics: `ili_fields`, `ili_last_fields`, `ili_flush_lsn`, and commit sequence numbers coordinate relogging, flushing, and datasync optimization. Study the precommit comment closely; the design intentionally delays inode-cluster-buffer pinning to preserve AGI -> AGF -> inode-buffer lock ordering.
