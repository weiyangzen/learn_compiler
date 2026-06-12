# Research: sources/gcc/libgcc/unwind-dw2-btree.h

## Purpose
This header implements the lock-aware B-tree used by modern libgcc fast-path frame registration. It indexes registered unwind objects by PC range so `_Unwind_Find_FDE` can locate manually registered `.eh_frame` data without global linear scans.

## Important APIs/Data Structures
- `struct version_lock` provides the optimistic/exclusive lock primitive used by nodes and the root.
- `struct btree_node`, `struct inner_entry`, `struct leaf_entry`, and `struct btree` define the tree layout.
- Public tree operations inside the header are `btree_init`, `btree_destroy`, `btree_insert`, `btree_remove`, and `btree_lookup`.
- Support routines include node allocation/free-list management, root splitting, leaf/inner splitting, eager merging, and optimistic validation.

## Control Flow
- Writers (`btree_insert`, `btree_remove`) take exclusive locks and walk downward with lock coupling, using eager split/merge so they do not need to backtrack.
- Readers (`btree_lookup`) take the opposite approach: they use optimistic lock coupling, repeatedly validating node/root version locks and restarting if concurrent mutation is detected.
- Removed nodes are not immediately freed; they are recycled through `free_list` because concurrent readers may still be traversing them.
- `btree_destroy` first disconnects the root atomically, then recursively releases the old tree and any free-list nodes.

## Dependencies
- Requires atomic builtins and `uintptr_type` from the including unwind source.
- Uses `gthr` condition variables/mutexes when available; otherwise exclusive contention falls back to spinning.
- Stores `struct object *` payloads from the FDE registration layer.

## Integration Points
- Included only by `unwind-dw2-fde.c` when `ATOMIC_FDE_FAST_PATH` is enabled.
- Serves both the object-keyed deregistration map and the PC-range lookup map.

## Risks
- Correctness depends on subtle memory-ordering and restart behavior; version-lock misuse would create heisenbugs under concurrent register/deregister activity.
- The code assumes registered ranges do not overlap; comments explicitly call this out when separators are repaired during insertion.
- Nodes are recycled, not freed immediately, so lifetime bugs would manifest as stale-reader crashes.

## Test/Build Signals
- Enabled only when thread and atomic prerequisites are present.
- Good validation signals are concurrent register/find/deregister stress tests and successful fallback to the older list-based path when the fast-path macros are unavailable.
