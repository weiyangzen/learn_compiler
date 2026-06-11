# Research: sources/bpf-next/fs/btrfs/extent-io-tree.c

Source group: `group-003533-0e77ce9ab021`
Grouped report: `Docs/researches/groups/group-003533-0e77ce9ab021_research.md`

## `sources/bpf-next/fs/btrfs/extent-io-tree.c`
- Purpose: implements the generic Btrfs extent-state range tree, an RB-tree over byte ranges with per-range state bits used for locks, delalloc, dirty tracking, and related metadata.
- Core data/behavior:
  - Uses `struct extent_state` nodes keyed by `[start, end]` inclusive ranges with `state` bitmask and waitqueue.
  - Supports state insertion, splitting, merging, waiting, counting, and range queries under `tree->lock`.
  - Tree lifetime helpers: `btrfs_extent_io_tree_init()`, `btrfs_extent_io_tree_release()`, slab cache init/free.
- Important symbols:
  - Allocation/debug: `alloc_extent_state()`, `btrfs_free_extent_state()`, debug leak tracking under `CONFIG_BTRFS_DEBUG`.
  - Structural helpers: `tree_search_for_insert()`, `tree_search_prev_next()`, `split_state()`, `merge_state()`, `insert_state()`.
  - Bit operations: `btrfs_set_extent_bit()`, `btrfs_clear_extent_bit_changeset()`, `btrfs_convert_extent_bit()`, `btrfs_lock_extent_bits()`, `btrfs_try_lock_extent_bits()`, `wait_extent_bit()`.
  - Queries: `btrfs_find_first_extent_bit()`, `btrfs_find_contiguous_extent_bit()`, `btrfs_find_delalloc_range()`, `btrfs_find_first_clear_extent_bit()`, `btrfs_count_range_bits()`, `btrfs_test_range_bit()`.
- Dependencies:
  - Depends on bit definitions and public API in `extent-io-tree.h`, plus `extent_io.h`, `btrfs_inode.h`, tracing, and messages/panic helpers.
  - Integrates with inode-specific delalloc accounting via callbacks like `btrfs_set_delalloc_extent()`, `btrfs_split_delalloc_extent()`, `btrfs_merge_delalloc_extent()`, `btrfs_clear_delalloc_extent()`.
- Integration role:
  - This is foundational shared infrastructure used by inode I/O trees, pinned/extcluded extent trees, transaction dirty-page tracking, device allocation state, and more.
  - The owner tag (`IO_TREE_*`) changes semantics: some trees carry an inode, others only `fs_info`.
- Risks:
  - Range surgery is subtle: many operations split one node into two or three logical parts and rely on merge rules after bit transitions.
  - Lock bits are exclusive and can sleep; other bits are mergeable. Mixing semantics incorrectly would corrupt synchronization.
  - `EXTENT_NOWAIT` is encoded as a pseudo-bit and must be masked out before state mutation.
  - Panic paths (`extent_io_tree_panic`) indicate corruption/logic bugs are treated as fatal.
- Study notes:
  - Understanding search/split/merge flow is key; most public helpers are wrappers over `set_extent_bit()` and `btrfs_clear_extent_bit_changeset()`.
  - Inclusive end offsets matter everywhere.
  - Cached extent-state pointers are an optimization but require tree-membership/refcount checks before reuse.
