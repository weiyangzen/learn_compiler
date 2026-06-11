# Research: sources/bpf-next/fs/xfs/xfs_bmap_item.c

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/xfs_bmap_item.c`
- Purpose: deferred bmap update logging (`BUI`/`BUD`) for redoable extent map/unmap operations, plus recovery and relogging.
- Important symbols: `xfs_bui_init`, `xfs_bui_release`, `xfs_bmap_update_log_item`, `xfs_bmap_update_create_intent`, `xfs_bmap_update_finish_item`, `xfs_bmap_recover_work`, `xfs_bmap_relog_intent`; recovery handlers `xlog_recover_bui_commit_pass2` and `xlog_recover_bud_commit_pass2`.
- Dependencies: XFS defer framework, extent-map validators, group intent refs (`xfs_group_intent_get/put`), inode iget for replay, `xfs_bmap_finish_one`.
- Integration role: crash-safe redo log layer for metadata extent updates, especially where work spans rolled transactions.
- Risks: code assumes exactly `XFS_BUI_MAX_FAST_EXTENTS == 1`; delayed-block accounting is pre-adjusted and must be undone on cancel; replay validates owner, extent ranges, flags, and realtime-vs-data-fork consistency.
- Study notes: despite the general-looking format, this implementation is intentionally single-extent-per-intent in the fast path.
