# Research: sources/bpf-next/fs/btrfs/locking.h

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/locking.h`
- Purpose: declarations and lock-related macros for tree locks, lockdep annotations, and DREW locks.
- Important symbols: `enum btrfs_lock_nesting`, `enum btrfs_lockdep_trans_states`, lockdep helper macros (`btrfs_might_wait_for_event`, `btrfs_lockdep_acquire/release`, inode/state variants), `btrfs_tree_unlock_rw`, `struct btrfs_drew_lock`, and the lock function prototypes. `static_assert(BTRFS_NESTING_MAX <= MAX_LOCKDEP_SUBCLASSES)` guards subclass budget.
- Dependencies: ties Btrfs internals to kernel lockdep APIs, waitqueues, atomics, and `extent_io.h`.
- Integration role: central contract for lock nesting classes and for annotating non-lock wait-event dependencies so lockdep can reason about them. `ioctl.c`’s io_uring encoded I/O path uses the inode lockdep acquire/release helpers declared here.
- Risks: macro-heavy API means misuse is easy and review-dependent. The distinction between write/read/event/state lockdep maps is semantic rather than type-checked.
- Study notes: read this before interpreting any Btrfs lockdep annotation; it explains why some waits are modeled as rwsem acquisition.
