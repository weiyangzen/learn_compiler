# Research: sources/gcc/gcc/et-forest.h

## Purpose
`et-forest.h` declares the public interface for a dynamic Euler-tour forest package. It exposes the node structure that callers manipulate and the operations for creating trees, linking/cutting nodes, querying ancestry, and reclaiming storage.

## Important APIs/data structures
- `struct et_node` is the caller-visible node representation. It stores opaque payload `data`, DFS numbering fields `dfs_num_in` and `dfs_num_out`, explicit tree-family links (`father`, `son`, `left`, `right`), and Euler-tour bookkeeping pointers `rightmost_occ` and `parent_occ`.
- Exported functions are `et_new_tree`, `et_free_tree`, `et_free_tree_force`, `et_free_pools`, `et_set_father`, `et_split`, `et_nca`, `et_below`, and `et_root`.
- The header uses `extern "C"` guards so the API can be consumed from C++ and C-compatible contexts.

## Control flow
- The declared API implies a simple lifecycle: create singleton trees with `et_new_tree`, mutate forest structure with `et_set_father` and `et_split`, ask structural questions with `et_nca`, `et_below`, and `et_root`, then clean up with either `et_free_tree` or `et_free_tree_force`.
- `et_free_pools` is a secondary lifecycle hook for releasing allocator pools after nodes have been removed.
- The presence of both ordinary and forceful free paths indicates that callers sometimes need structurally safe deletion and sometimes only need raw reclamation.

## Dependencies
- The header itself is lightweight and depends mainly on standard C/C++ linkage constructs and the definition of `bool`.
- It forward-references the internal `struct et_occ` through pointers in `et_node`, making the public node type partially aware of implementation details without exposing the occurrence layout.

## Integration points
- Consumers can embed arbitrary payloads via the `data` field while using the forest package for structural queries.
- The explicit `dfs_num_in`/`dfs_num_out` fields suggest integration with analyses that want to cache or correlate DFS numbering alongside the dynamic structure.
- Because the API is C-compatible and pointer-based, it is easy to integrate into older GCC subsystems without imposing templates or C++ ownership abstractions.

## Risks
- The public exposure of many structural pointers means callers can observe and potentially misuse internal-looking state; the API depends on discipline rather than hard encapsulation.
- The header offers no guardrails around whether `et_free_tree_force` is safe for a given caller context.
- Since `et_node` includes both abstract-tree links and implementation-specific occurrence links, consumers may be tempted to rely on fields that should really be treated as package-managed.

## Test/build signals
- The header contains no tests.
- Interface stability is helped by the very small function set, and compile-time consumers will break quickly if signatures drift from the implementation.
- Runtime confidence comes primarily from the selftests in `et-forest.cc`, which exercise the declared API directly.
