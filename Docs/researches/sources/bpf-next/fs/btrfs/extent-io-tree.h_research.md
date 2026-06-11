# Research: sources/bpf-next/fs/btrfs/extent-io-tree.h

Source group: `group-003533-0e77ce9ab021`
Grouped report: `Docs/researches/groups/group-003533-0e77ce9ab021_research.md`

## `sources/bpf-next/fs/btrfs/extent-io-tree.h`
- Purpose: public definitions for the extent-state tree subsystem.
- Important symbols/configuration:
  - Extent state bits enum includes dirty, lock, DIO lock, delalloc, boundary, qgroup/data/meta reservation control bits, `EXTENT_CLEAR_ALL_BITS`, and pseudo-bit `EXTENT_NOWAIT`.
  - Derived masks: `EXTENT_DO_ACCOUNTING`, `EXTENT_CTLBITS`, `EXTENT_LOCK_BITS`.
  - Reused allocation-tree aliases: `CHUNK_ALLOCATED`, `CHUNK_TRIMMED`, `CHUNK_STATE_MASK`.
  - Owner enum `IO_TREE_*` identifies how a tree is used and whether `inode` or `fs_info` is valid.
  - `struct extent_io_tree` and `struct extent_state` define the core in-memory ABI for this subsystem.
- Exported APIs:
  - Init/release, set/clear/lock helpers, range queries, contiguous/delalloc search, range counting, cache-slab lifecycle, and `btrfs_next_extent_state()`.
  - Inline wrappers provide common operations like `btrfs_lock_extent()`, `btrfs_unlock_extent()`, `btrfs_clear_extent_dirty()`, and DIO-specific lock helpers.
- Dependencies:
  - Includes RB-tree, spinlock, refcount, waitqueue primitives and `misc.h`; forward-declares `btrfs_fs_info`, `btrfs_inode`, `extent_changeset`.
- Integration role:
  - Establishes the contract that many Btrfs subsystems use for per-range state management and synchronization.
- Risks:
  - Bit namespace mixes persistent state bits and control/request bits; callers must distinguish them correctly.
  - `struct extent_state` layout and semantics are heavily relied upon by the implementation and tracing/debug code.
- Study notes:
  - Read this header first to understand bit meanings, then `extent-io-tree.c` for mutation rules and lock/wait behavior.
