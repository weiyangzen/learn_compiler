# Research: sources/bpf-next/fs/xfs/xfs_refcount_item.c

Source group: `group-003706-c38c2198f754`
Grouped report: `Docs/researches/groups/group-003706-c38c2198f754_research.md`

## `sources/bpf-next/fs/xfs/xfs_refcount_item.c`
- Purpose: deferred-log intent/done item implementation for refcount btree updates, including runtime logging, deferred execution, and log recovery.
- Important symbols: `xfs_cui_log_item`/`xfs_cud_log_item` lifecycle (`xfs_cui_init`, `xfs_cui_release`, `xfs_refcount_update_create_intent`, `xfs_refcount_update_create_done`), `xfs_refcount_defer_add`, `xfs_refcount_update_finish_item`, `xfs_refcount_recover_work`, and the defer-op descriptors `xfs_refcount_update_defer_type` / `xfs_rtrefcount_update_defer_type`.
- Configuration/feature branches: separate log item types for data vs realtime (`XFS_LI_CUI[_RT]`, `XFS_LI_CUD[_RT]`); `CONFIG_XFS_RT` enables realtime-specific finish/create/recovery, otherwise recovered RT items are treated as corruption.
- Dependencies: transaction/log/AIL infrastructure, deferred-op framework, refcount update executor (`xfs_refcount_finish_one`, `xfs_rtrefcount_finish_one`), recovery helpers, and rtgroup/AG grouping.
- Integration role: this is the journaling contract that makes multi-transaction refcount updates crash-recoverable. Reflink and COW paths ultimately depend on this machinery.
- Risks: correctness depends on dual-reference lifetime rules between committed intent items, done items, and unpin ordering; recovery rejects malformed extents and can escalate to filesystem corruption.
- Study notes: the core flow is create intent -> queue deferred updates -> finish items into btrees -> log done item -> recovery replays unfinished intents. The comments around refcounts and AIL ordering are key.
