# Research: sources/bpf-next/fs/btrfs/ctree.h

Source group: `group-003531-54785df7f919`
Grouped report: `Docs/researches/groups/group-003531-54785df7f919_research.md`

## `sources/bpf-next/fs/btrfs/ctree.h`
- Purpose: public declarations and core in-memory types for Btrfs tree manipulation.
- Important symbols/config:
  - `struct btrfs_path`: carries nodes, slots, lock state, readahead mode, lowest level, and multiple behavioral flags that shape search semantics.
  - `struct btrfs_root`: large in-memory root object containing root metadata, dirty tracking, inode/delalloc/ordered-extent tracking, logging state, qgroup state, relocation state, and lifetime/reference fields.
  - Readahead mode enum: `READA_NONE`, `READA_BACK`, `READA_FORWARD`, `READA_FORWARD_ALWAYS`.
  - Convenience macros: `BTRFS_PATH_AUTO_FREE`, `BTRFS_PATH_AUTO_RELEASE`, `btrfs_for_each_slot`.
  - Geometry helpers: `BTRFS_LEAF_DATA_SIZE()`, `BTRFS_MAX_ITEM_SIZE()`, `BTRFS_NODEPTRS_PER_BLOCK()`, `BTRFS_MAX_XATTR_SIZE()`.
  - Inline key comparison fast path: `btrfs_comp_keys()` is little-endian optimized.
- Dependencies:
  - Includes UAPI tree definitions plus Btrfs locking/accessor headers; this header sits near the center of the filesystem’s metadata layer.
- Integration role:
  - Defines the main metadata structures and function prototypes used throughout the filesystem.
  - Encodes policy in flags and helpers rather than just data layout; consumers of `btrfs_search_slot()` must understand this header.
- Risks:
  - `struct btrfs_root` mixes many subsystems; misuse of state bits or counters can affect transactions, logging, relocation, quotas, and ordered extents.
  - `struct btrfs_path` flags are combinatorial and easy to misuse in new callers, especially `skip_locking`, `search_commit_root`, `need_commit_sem`, and `nowait`.
- Study notes:
  - Treat `btrfs_path` as part of the search API contract, not a passive result object.
  - The inline helpers around root transid/log state use `READ_ONCE`/`WRITE_ONCE`, signaling intentional lockless reads in hot paths.
