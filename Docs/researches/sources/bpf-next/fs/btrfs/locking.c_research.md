# Research: sources/bpf-next/fs/btrfs/locking.c

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/locking.c`
- Purpose: implements tree-lock wrappers, root-node lock acquisition loops, lockdep class assignment/reset, and the custom DREW lock primitive.
- Important symbols/configuration: `btrfs_tree_{read_,}lock[_nested]`, `btrfs_try_tree_read_lock`, `btrfs_unlock_up_safe`, `btrfs_{read_,try_}lock_root_node`, `btrfs_set_buffer_lockdep_class`, `btrfs_maybe_reset_lockdep_class`, and `btrfs_drew_*`. Lockdep keysets are compiled only with `CONFIG_DEBUG_LOCK_ALLOC`; owner tracking is only active with `CONFIG_BTRFS_DEBUG`.
- Dependencies: uses `extent_buffer->lock`, root/node accessors from `ctree.h`, tracepoints, waitqueues, and atomic counters. DREW lock users are external; this file only provides the primitive.
- Integration role: standardizes how Btrfs tree nodes are locked and how lockdep interprets nested tree operations. The DREW lock provides the A-B exclusion used by snapshot-related paths in `ioctl.c`.
- Risks: lock ordering assumptions are encoded in subclasses and comments rather than enforced by type system. The DREW lock intentionally favors readers; misuse could starve writers or hide race assumptions. `btrfs_lock_root_node()` loops until `root->node` stabilizes, so callers rely on reference/lifetime rules being correct.
- Study notes: the lockdep keyset table is important context for interpreting lockdep reports; the DREW comments explain the unusual semantics better than the code itself.
