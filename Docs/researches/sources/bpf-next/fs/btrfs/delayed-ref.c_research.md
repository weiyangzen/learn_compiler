# Research: sources/bpf-next/fs/btrfs/delayed-ref.c

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/delayed-ref.c`
- Purpose: implements delayed extent backref processing and reservation management. It buffers extent reference changes in per-bytenr heads plus per-ref rbtrees so extent-tree updates can be merged and flushed later.
- Important symbols: reservation side `btrfs_delayed_refs_rsv_release()`, `btrfs_update_delayed_refs_rsv()`, `btrfs_delayed_refs_rsv_refill()`; ref storage/merge side `add_delayed_ref()`, `add_delayed_ref_head()`, `insert_delayed_ref()`, `btrfs_merge_delayed_refs()`, `btrfs_select_ref_head()`, `btrfs_select_delayed_ref()`, `btrfs_destroy_delayed_refs()`. Comparison helpers `comp_refs()`/`tree_insert()` define rbtree identity.
- Dependencies/integration/risks: integrates with qgroup extent tracing, transaction-local delayed reserve, global delayed refs reserve, tree-mod-log sequencing, and block-group accounting for reserved-but-not-inserted extents. Key risk areas are sequence-sensitive merge rules, special handling for `BTRFS_ADD_DELAYED_EXTENT` via `must_insert_reserved`, and cleanup on abort where reserved bytes may need to become pinned bytes. The zoned reservation cap check is another visible policy hook.
