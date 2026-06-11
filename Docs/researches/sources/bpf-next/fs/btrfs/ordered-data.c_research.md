# Research: sources/bpf-next/fs/btrfs/ordered-data.c

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/ordered-data.c`
- Purpose: manages ordered extents, which track in-flight file writes until I/O completion and metadata finalization.
- Important symbols: ordered-tree search/insert helpers, `btrfs_alloc_ordered_extent`, `btrfs_add_ordered_sum`, `btrfs_finish_ordered_extent`, `btrfs_mark_ordered_io_finished`, `btrfs_wait_ordered_range`, lookup helpers, `btrfs_wait_ordered_extents/roots`, range lock-and-flush helpers, `btrfs_split_ordered_extent`, and init/exit for `btrfs_ordered_extent_cache`.
- Dependencies: inode/root/fs structures, qgroup accounting, extent I/O locking, workqueues, delayed iput, writeback/filemap, logging, and transaction pending-order tracking.
- Integration role: this is the bridge between data I/O completion and persistent metadata updates. It maintains per-inode RB trees and per-root/global lists, queues finish work, coordinates fsync/writeback ordering, and releases qgroup/delalloc resources at the right time.
- Risks: concurrency is dense: multiple locks (`ordered_tree_lock`, root/global ordered lists, transaction state), reference counting, and waitqueue signaling must stay consistent. Split logic forbids compressed extents and partially completed extents. Error handling is subtle because writeback errors must still allow ordered extent completion before new writes/fdatasync paths proceed.
- Study notes: model each ordered extent as a lifecycle object: allocate -> insert -> decrement `bytes_left` on I/O completion -> queue finish work -> remove from trees/lists -> final put. The comments around fast fsync interaction are especially important.
