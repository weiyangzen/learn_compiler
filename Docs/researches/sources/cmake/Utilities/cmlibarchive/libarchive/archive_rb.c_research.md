# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_rb.c

## Purpose
Implements a reusable intrusive red-black tree for libarchive internal data structures.

## Important APIs/data structures
- Public internal entry points: `__archive_rb_tree_init`, `__archive_rb_tree_insert_node`, `__archive_rb_tree_find_node`, `__archive_rb_tree_find_node_geq`, `__archive_rb_tree_find_node_leq`, `__archive_rb_tree_remove_node`, and `__archive_rb_tree_iterate`.
- Internal macros encode node parent, color, and left/right position inside `rb_info` low bits.
- Rebalancing helpers include `__archive_rb_tree_reparent_nodes`, `__archive_rb_tree_insert_rebalance`, `__archive_rb_tree_removal_rebalance`, and pruning/swap helpers.
- Nodes are intrusive `struct archive_rb_node` instances embedded in caller-owned records.

## Control flow
Initialization stores the comparison callbacks and clears the root. Insert walks the tree using the caller's compare function, rejects duplicates, links the node as a red leaf, and rebalances if the parent is also red. Lookup functions walk left or right based on signed comparison results, with dedicated greater-or-equal and less-or-equal variants preserving the last qualifying node. Removal first chooses among the classic cases: delete a childless node directly, prune a black-red branch cheaply, or swap with a stand-in successor/predecessor before rebalancing. Iteration descends to tree minima/maxima or finds the next/previous node relative to a current node.

## Dependencies
- `archive_rb.h` for structure declarations and callback types.
- Standard `stddef.h` plus platform integer types from `archive_platform.h`.

## Integration points
`archive_match.c` uses this tree to store pathname-keyed timestamp exclusion entries, but the implementation is generic enough for other intrusive ordered sets inside libarchive.

## Risks
The implementation is low-level and macro-heavy, packing flags into pointer bits and relying on intrusive node ownership. Any caller that violates comparison ordering, node lifetime, or duplicate-key assumptions can corrupt the tree. The signed comparison convention is unusual: positive means first node is less than second/key.

## Test/build signals
Good signals include insert/find/remove sequencing, duplicate insert rejection, iterator order, `find_node_geq/leq` boundary behavior, and randomized stress tests that verify tree invariants after mixed operations. Integration tests in `archive_match.c` also exercise real-world usage.

