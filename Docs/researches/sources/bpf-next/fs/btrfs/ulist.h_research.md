# Research: sources/bpf-next/fs/btrfs/ulist.h

Source group: `group-003548-403150f49bef`
Grouped report: `Docs/researches/groups/group-003548-403150f49bef_research.md`

## `sources/bpf-next/fs/btrfs/ulist.h`
Purpose: declares the `ulist` container and its iterator/add/remove API.

Important symbols/configuration: `struct ulist_iterator`, `struct ulist_node`, and `struct ulist` expose the minimal state shape. `ulist_add_merge_ptr()` adapts pointer aux data to the `u64` storage model, with a 32-bit special case using `uintptr_t` conversion. `ULIST_ITER_INIT()` resets iteration.

Dependencies: Linux types, list, and rbtree headers.

Integration role: reusable Btrfs-local uniqueness set abstraction for address- or ID-based traversals.

Risks: pointer aux conversion depends on architecture width; callers must pass initialized `old_aux` when using the 32-bit helper path.

Study notes: the header makes clear that only add/delete/enumerate are supported; there is no general update or stable-order traversal API.
