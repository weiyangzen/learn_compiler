# Research: sources/bpf-next/fs/fs-writeback.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/fs-writeback.c`
- Purpose: core VFS writeback engine for dirty inodes/pages, flusher work scheduling, sync/writeback APIs, lazytime handling, and optional cgroup-writeback ownership switching.
- Important symbols: `struct wb_writeback_work`, `wb_queue_work()`, `wb_writeback()`, `writeback_sb_inodes()`, `__writeback_single_inode()`, `writeback_single_inode()`, `__mark_inode_dirty()`, `sync_inodes_sb()`, `wakeup_flusher_threads*()`, dirtytime delayed work, plus many `CONFIG_CGROUP_WRITEBACK` helpers such as `inode_switch_wbs()`.
- Dependencies/integration: deeply integrated with `bdi_writeback`, inode state bits (`I_DIRTY*`, `I_SYNC`, `I_WB_SWITCH`), address_space tags, block plugging, superblock sync locking, memcg CSS IDs, and tracepoints.
- Risks: highly concurrency-sensitive; correctness depends on paired barriers, list-lock/i_lock ordering, and careful handling of inodes moving between wb domains. Cgroup-writeback ownership switching is intentionally heuristic, not exact.
- Study notes: operationally there are three major flows: background/periodic flush scheduling, per-inode synchronous writeback APIs, and dirty-list bookkeeping when inodes are marked dirty or requeued after partial progress.
