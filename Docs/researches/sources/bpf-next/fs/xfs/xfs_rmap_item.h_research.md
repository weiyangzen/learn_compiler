# Research: sources/bpf-next/fs/xfs/xfs_rmap_item.h

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_rmap_item.h`
- Purpose: declarations and in-core shapes for rmap intent/done log items.
- Important symbols: `XFS_RUI_MAX_FAST_EXTENTS`, `struct xfs_rui_log_item`, `xfs_rui_log_item_sizeof`, `struct xfs_rud_log_item`, `xfs_rmap_defer_add`, `xfs_rui_log_space`, `xfs_rud_log_space`.
- Dependencies: consumed by rmap update code and recovery/log infrastructure; relies on log-format definitions elsewhere.
- Integration role: defines the fixed interface for batching rmap operations into journal items and the fast allocation threshold.
- Risks: as with refcount items, structure sizing is log-format sensitive.
- Study notes: the comments are useful for transaction sequencing expectations: first transaction records the intent; later transactions complete rmap/bnobt/cntbt work and log done items.
