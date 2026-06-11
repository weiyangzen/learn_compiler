# Research: sources/bpf-next/fs/xfs/xfs_attr_inactive.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_attr_inactive.c`
- Purpose: tears down an inode’s attribute fork during inactivation by invalidating remote-value buffers, recursively dismantling attr trees, truncating extents, and removing in-core/on-disk attr fork state.
- Important symbols: `xfs_attr3_rmt_stale`, `xfs_attr3_leaf_inactive`, `xfs_attr3_node_inactive`, `xfs_attr3_root_inactive`, `xfs_attr_inactive`.
- Dependencies: attr btree/leaf helpers, remote-attr buffer invalidation, transactions, extent truncation, sickness marking (`xfs_dirattr_mark_sick`).
- Integration role: cleanup path for inode reclaim/unlink when xattrs exist.
- Risks: recursive tree walk is depth-checked against `XFS_DA_NODE_MAXDEPTH`; many corruption exits mark the attr fork sick; transaction rolling mid-teardown is required for large trees; in-core fork is zapped even on error, so failure handling is asymmetric between incore and ondisk state.
- Study notes: the “reinitialize root/leaf before truncating extents” step is the crash-consistency detail to remember.
