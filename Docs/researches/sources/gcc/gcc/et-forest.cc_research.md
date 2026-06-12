# Research: sources/gcc/gcc/et-forest.cc

## Purpose
`et-forest.cc` implements an Euler-tour forest data structure using splay trees plus per-node occurrence records. Its goal is to support dynamic forest operations such as linking a node under a parent, cutting an edge, querying nearest common ancestors, testing ancestry, and finding roots with logarithmic or polylogarithmic behavior.

## Important APIs/data structures
- Internal `struct et_occ` is the key splay-tree node. It records the represented `et_node`, parent/left/right links in the splay tree, a relative `depth`, subtree minimum `min`, and the occurrence `min_occ` at which that minimum is attained.
- Memory management is pooled through `object_allocator<et_node> et_nodes` and `object_allocator<et_occ> et_occurrences`.
- Internal helpers such as `set_depth`, `set_depth_add`, `set_prev`, `set_next`, `et_recomp_min`, and especially `et_splay` maintain splay-tree invariants and cached minimum-depth information.
- Public operations implemented here are `et_new_tree`, `et_free_tree`, `et_free_tree_force`, `et_free_pools`, `et_set_father`, `et_split`, `et_nca`, `et_below`, and `et_root`.
- Under `CHECKING_P`, the file also provides selftests in `namespace selftest` and optional heavy debug sanity checks under `DEBUG_ET`.

## Control flow
- `et_new_tree` allocates an `et_node`, initializes tree-family links to null, and creates a single rightmost occurrence for the singleton Euler-tour representation.
- `et_set_father` links a tree under a new parent by creating a fresh parent occurrence, splaying the parent's rightmost occurrence and the child's rightmost occurrence, then stitching the corresponding Euler-tour fragments together while also updating sibling-ring links in the explicit tree structure.
- `et_split` cuts the edge from a node to its father. It splays the child's rightmost occurrence and parent occurrence, detaches the relevant splay subtrees, resets cached depth/min state on the child's rightmost occurrence, removes the extra parent occurrence, and repairs the explicit sibling-ring/tree links.
- `et_nca` splays both queried nodes' rightmost occurrences, determines whether they belong to the same represented tree, and if so computes the nearest common ancestor by comparing occurrence depths and subtree minimum-depth information.
- `et_below` similarly uses splaying and subtree relationships to determine whether one node is an ancestor of another, with explicit restoration logic when the nodes are in different trees.
- `et_root` splays a node's rightmost occurrence, walks to the rightmost occurrence in the represented path, splays it, and returns the corresponding `et_node` as the root.
- `et_free_tree` maintains forest consistency by repeatedly splitting child edges and the parent edge before freeing the node's occurrences; `et_free_tree_force` skips structural maintenance and simply removes the node and any directly owned occurrences.

## Dependencies
- The file includes `config.h`, `system.h`, `coretypes.h`, `alloc-pool.h`, `et-forest.h`, and `selftest.h`.
- Optional debug-only checking uses `backend.h` and `hard-reg-set.h`.
- Assertions and selftests rely on GCC's checking infrastructure (`gcc_assert`, `ASSERT_EQ`, `ASSERT_TRUE`, `ASSERT_FALSE`).

## Integration points
- Other GCC code can treat this file as a standalone dynamic-forest service through the C-compatible API declared in `et-forest.h`.
- Pool allocators and optional `et_free_pools` integration make it suitable for repeated allocation bursts inside compiler analyses without using general-purpose heap allocation per node/occurrence.
- The selftest entrypoint `selftest::et_forest_cc_tests` integrates with GCC's broader selftest framework when `CHECKING_P` builds are enabled.

## Risks
- The implementation is algorithmically dense. Correctness depends on subtle splay-tree invariants, cached depth/min propagation, and mirrored updates between the Euler-tour representation and the explicit father/son/left/right tree links.
- `et_free_tree_force` is intentionally unsafe with respect to other nodes. Callers must only use it when they know no remaining structure depends on the removed node's relationships.
- `DEBUG_ET` sanity checks are disabled by default because they are "awfully slow", which means ordinary builds rely on the production logic without exhaustive runtime validation.
- The API uses raw pointers and mutable intrusive links everywhere, so misuse by callers can corrupt the structure quickly.

## Test/build signals
- This file has meaningful in-file selftests under `CHECKING_P`: `test_single_node`, `test_simple_tree`, and `test_disconnected_nodes`, all run via `et_forest_cc_tests`.
- The selftests exercise creation, root lookup, ancestry checks, linking, disconnected components, and forced/free operations, giving better local confidence than most GCC utility files.
- Additional debug-only sanity routines exist under `DEBUG_ET`, but they are not enabled by standard checking builds because of performance cost.
