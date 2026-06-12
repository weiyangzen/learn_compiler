# Research: sources/gcc/gcc/dominance.cc

## Purpose
`dominance.cc` computes and maintains dominator and post-dominator information for GCC CFGs. Its core algorithm is Lengauer-Tarjan with union-find/path compression, and the file also contains fast-query numbering, incremental maintenance helpers, region-specific computation, verification, and debug/dot dumping utilities.

## Important APIs/Data Structures
- Internal engine: anonymous-namespace `dom_info`, which owns DFS, semidominator, bucket, union-find, and block-mapping arrays.
- Core internal methods: `dom_init`, `calc_dfs_tree_nonrec`, `calc_dfs_tree`, `compress`, `eval`, `link_roots`, and `calc_idoms`.
- Public computation/teardown APIs: `calculate_dominance_info`, `calculate_dominance_info_for_region`, `free_dominance_info`, and `free_dominance_info_for_region`.
- Query/update APIs: `get_immediate_dominator`, `set_immediate_dominator`, `get_dominated_by`, `get_dominated_by_region`, `get_dominated_to_depth`, `get_all_dominated_blocks`, `redirect_immediate_dominators`, `nearest_common_dominator`, `nearest_common_dominator_for_set`, `dominated_by_p`, `bb_dom_dfs_in`, and `bb_dom_dfs_out`.
- Incremental maintenance APIs: `recompute_dominator`, `iterate_fix_dominators`, `add_to_dominance_info`, and `delete_from_dominance_info`.
- State/debug helpers: `dom_info_state`, `set_dom_info_availability`, `dom_info_available_p`, `verify_dominators`, `debug_dominance_info`, and `dot_dominance_tree`.

## Control Flow
- Full recomputation starts in `calculate_dominance_info`: allocate `et_node` trees for each block, build DFS numbering through `dom_info::calc_dfs_tree`, compute immediate dominators via `calc_idoms`, then connect Euler-tour forest parent links with `et_set_father`.
- In post-dominator mode, `calc_dfs_tree` creates fake exit edges for `noreturn` or infinite-loop regions so reverse reachability forms a usable tree or forest.
- Fast O(1) dominance queries are enabled later by `compute_dom_fast_query`, which assigns DFS in/out numbers across the Euler-tour tree.
- `dominated_by_p` dispatches between the fast in/out interval check and the slower `et_below` query depending on `dom_state`.
- Incremental repair through `iterate_fix_dominators` first prunes trivially solvable blocks, splits affected nodes out of the existing tree, constructs a reduced graph over the changed region, computes a dominator tree for that reduced graph, and then reattaches immediate dominators in CFG terms.
- Region-specific computation mirrors the full-function path but only allocates and walks the supplied block vector.

## Dependencies
- Uses CFG analysis and graph infrastructure from `cfganal.h`, `graphds.h`, and `et-forest.h`.
- Uses GCC time accounting through `timevar.h`.
- Uses `diagnostic-core.h` for verifier error reporting.
- Relies on `basic_block`, edge iterators, bitmap operations, and CFG globals such as `cfun`.

## Integration Points
- Central provider of dominance data for optimizers, SSA construction, CFG transformations, and analyses that need immediate dominators or dominance queries.
- Stores resulting structure in each basic block's `bb->dom[dir_index]` Euler-tour node and in function CFG state fields such as `x_dom_computed` and `x_n_bbs_in_dom_tree`.
- Incremental APIs allow CFG mutation passes to preserve or cheaply repair dominance information instead of forcing global recomputation.
- Debug dot dumping integrates naturally with Graphviz-based investigation workflows.

## Risks
- Post-dominator handling is materially more complex because of fake exit edges and reverse-unreachable blocks; subtle CFG corner cases can produce incorrect post-dominator trees.
- The incremental algorithm in `iterate_fix_dominators` is heuristic-heavy and explicitly only supports dominators, not post-dominators.
- Many operations depend on consistency between Euler-tour forest state and CFG edges; partial updates can leave stale fast-query numbering or invalid parent links.
- Region computation assumes reducibility and careful block ordering conventions; misuse would produce structurally valid but semantically wrong results.

## Test/Build Signals
- There are no dedicated selftests in this file.
- `verify_dominators` recomputes the tree from scratch and compares immediate dominators, providing a strong checking-build invariant.
- The file contains debug dump helpers and many `gcc_assert` checks, which are useful signals when CFG maintenance code violates dominance assumptions.
