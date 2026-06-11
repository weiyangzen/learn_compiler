# Research: sources/bpf-next/fs/btrfs/extent-tree.c

Source group: `group-003534-e0e4d8f5670c`
Grouped report: `Docs/researches/groups/group-003534-e0e4d8f5670c_research.md`

## `sources/bpf-next/fs/btrfs/extent-tree.c`
Implements most of Btrfs extent management: extent/backref lookup and mutation, delayed-ref execution, block-group space accounting, discard/trim, extent allocation, tree-block lifecycle, and snapshot/subtree deletion. It is the main bridge between on-disk extent items/backrefs and higher-level transaction, relocation, qgroup, free-space, and zoned-device logic.

Important symbols/configuration:
- Backref handling: `btrfs_lookup_extent_info()`, `lookup_inline_extent_backref()`, `insert_inline_extent_backref()`, `update_inline_extent_backref()`, `lookup_extent_data_ref()`, `insert_extent_data_ref()`, `lookup_tree_block_ref()`, `__btrfs_inc_extent_ref()`, `__btrfs_free_extent()`.
- Delayed refs pipeline: `run_delayed_data_ref()`, `run_delayed_tree_ref()`, `run_one_delayed_ref()`, `btrfs_run_delayed_refs()`, `btrfs_run_delayed_refs_for_head()`, `cleanup_ref_head()`. These merge queued ref changes with committed extent-tree state.
- Allocation and free-space: `find_free_extent()`, `btrfs_reserve_extent()`, `alloc_reserved_file_extent()`, `alloc_reserved_tree_block()`, `alloc_reserved_extent()`, `pin_down_extent()`, `unpin_extent_range()`.
- Tree-block lifecycle: `btrfs_alloc_tree_block()`, `btrfs_init_new_buffer()`, `btrfs_free_tree_block()`.
- Snapshot deletion walk: `btrfs_drop_snapshot()`, `btrfs_drop_subtree()`, plus the `walk_control` state machine and helpers `walk_down_tree()` / `walk_up_tree()`.
- Discard/trim: `btrfs_issue_discard()`, `btrfs_discard_extent()`, `btrfs_trim_fs()`, `btrfs_trim_free_extents()`.
- Feature/config gates materially change behavior: `SKINNY_METADATA`, `SIMPLE_QUOTA`, `MIXED_GROUPS`, zoned mode, `CONFIG_BTRFS_DEBUG`, `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`, and optional `SCRAMBLE_DELAYED_REFS`.

Dependencies and integration role:
- Depends directly on extent-tree storage roots (`btrfs_extent_root()`), delayed-ref trees, free-space tree/cache, block groups/space-info, qgroup accounting, csum root deletion, relocation/remap support, zoned allocation state, and device replace/discard plumbing.
- Uses `btrfs_trans_handle` as the transaction boundary for all on-disk mutations and frequently aborts the transaction on structural inconsistencies (`-EUCLEAN` paths).
- Integrates metadata and data extent semantics in one file; owner interpretation changes at `BTRFS_FIRST_FREE_OBJECTID` and drives data-vs-tree ref logic.

Risks and invariants:
- Extremely lock/order sensitive: code interleaves tree-path locks, delayed-ref root spinlock, delayed-ref-head mutex/spinlock, block-group locks, and space-info locks. Several retry loops exist specifically to avoid races with delayed-ref execution.
- Inline-vs-keyed backref transitions are subtle; many paths assume exact slot adjacency or item layouts when deleting/updating refs.
- Corruption handling is defensive but invasive: many unexpected sizes/refcounts/types call `btrfs_abort_transaction()`.
- Allocation policy is bifurcated: clustered allocator and zoned sequential allocator have different loop/fallback semantics and dedicated block-group handling for tree-log/relocation users.
- `btrfs_cross_ref_exist()` explicitly allows false positives to avoid false negatives under concurrency.

Study notes:
- Read in four passes: backref encoding and lookup, delayed-ref execution, free-space/allocation loop, then snapshot-drop walker.
- The key conceptual split is “committed extent tree state” plus “in-flight delayed refs”; many helpers compute effective refcount/flags by merging both.
- For metadata extents, track old “fat” extent items versus `SKINNY_METADATA` paths; many search fallbacks exist solely for this compatibility mode.
- Snapshot deletion is a state machine over shared vs exclusive blocks: `DROP_REFERENCE` drops refs/free blocks, `UPDATE_BACKREF` converts shared subtrees to full backrefs before continuing.
