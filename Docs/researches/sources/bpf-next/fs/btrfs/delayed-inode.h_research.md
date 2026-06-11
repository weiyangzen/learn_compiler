# Research: sources/bpf-next/fs/btrfs/delayed-inode.h

Source group: `group-003532-7bd9285d6299`
Grouped report: `Docs/researches/groups/group-003532-7bd9285d6299_research.md`

## `sources/bpf-next/fs/btrfs/delayed-inode.h`
- Purpose: declares delayed inode/data structures and APIs for deferred inode and dir-index work.
- Important symbols/config: `struct btrfs_delayed_node` holds inode identity, queued inode item image, insertion/deletion rbtrees, reservation state, batching state for dir indexes, refcounting, and debug trackers; `struct btrfs_delayed_item` holds one delayed dir index operation plus logging/readdir linkage. Flag bits `BTRFS_DELAYED_NODE_IN_LIST`, `BTRFS_DELAYED_NODE_INODE_DIRTY`, and `BTRFS_DELAYED_NODE_DEL_IREF` drive state transitions.
- Integration/study notes: debug-only ref tracking wrappers are compiled behind `CONFIG_BTRFS_DEBUG` and the `REF_TRACKER` mount option. This header is useful for understanding invariants such as “insertion items reserve per-leaf metadata, deletion items reserve per-item metadata” and why multiple list heads exist on the same item/node.
