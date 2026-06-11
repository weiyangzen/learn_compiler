# Research: sources/bpf-next/fs/btrfs/extent-tree.h

Source group: `group-003534-e0e4d8f5670c`
Grouped report: `Docs/researches/groups/group-003534-e0e4d8f5670c_research.md`

## `sources/bpf-next/fs/btrfs/extent-tree.h`
Public interface for the extent-tree subsystem. It exposes the allocator/refcount/snapshot/trim entry points used by the rest of Btrfs and defines the allocator control structure shared with `extent-tree.c`.

Important symbols/configuration:
- `enum btrfs_extent_allocation_policy` selects clustered vs zoned allocation behavior.
- `struct find_free_extent_ctl` carries all allocator state: requested sizes, flags/profile, hinting, caching progress, loop phase, clustering state, result fields, and zoned special cases (`for_treelog`, `for_data_reloc`).
- `enum btrfs_inline_ref_type` distinguishes data/block/any validation modes for inline backref parsing.
- Exported APIs cover: delayed refs (`btrfs_run_delayed_refs()`), lookup (`btrfs_lookup_data_extent()`, `btrfs_lookup_extent_info()`), allocation/free (`btrfs_reserve_extent()`, `btrfs_free_reserved_extent()`, `btrfs_alloc_tree_block()`, `btrfs_free_tree_block()`), refcount modification (`btrfs_inc_ref()`, `btrfs_dec_ref()`, `btrfs_free_extent()`, `btrfs_inc_extent_ref()`), commit cleanup (`btrfs_finish_extent_commit()`), discard/trim (`btrfs_discard_extent()`, `btrfs_trim_fs()`), and snapshot deletion (`btrfs_drop_snapshot()`, `btrfs_drop_subtree()`).

Dependencies and integration role:
- Pulls in `block-group.h` and `locking.h`, and forward-declares core Btrfs transaction/tree structures to keep call sites decoupled from implementation details.
- Serves as the contract boundary for callers in transaction, relocation, log replay, free-space, and inode/writeback paths.

Risks and study notes:
- The header exposes a large, stateful surface; many functions require callers to already hold the right transaction/path/tree locks, but those preconditions are mostly implicit here and enforced in the `.c` file.
- `find_free_extent_ctl` is effectively internal despite living in the header; its many mutable fields reflect the allocator’s multi-phase retry algorithm, so changes to it are high-risk.
- Best studied alongside the implementation: map each exported function to its subsystem role rather than reading this as a standalone API spec.
