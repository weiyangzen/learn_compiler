# Research: sources/gcc/gcc/gimple-range-path.cc

## Purpose
`gimple-range-path.cc` implements `path_range_query`, GCC's path-sensitive ranger that computes SSA ranges and relations as if control flowed through one explicit sequence of basic blocks. The implementation targets jump-threading style questions, especially whether exit conditions become constant or refined when evaluated on a chosen path.

## Important APIs/Data Structures
The main implementation type is `path_range_query`, backed by:
- `m_cache`, a path-local SSA range cache.
- `m_path`, the reversed block path being simulated.
- `m_exit_dependencies`, a bitmap of SSA names worth solving.
- `m_ranger`, the owning `gimple_ranger` used for entry values and external context.
- `m_relation`, replaced in the constructor with a `path_oracle` layered over the ranger's base relation oracle.

Key methods are:
- `reset_path`: installs a new path, clears cache state, and triggers recomputation.
- `range_of_expr` / `internal_range_of_expr`: answer path-exit value queries, caching path-local results and marking the path undefined if any query resolves to `undefined`.
- `range_of_stmt`: folds a statement using either plain range folding or relation-aware folding through `jt_fur_source`.
- `compute_exit_dependencies`: starts from GORI imports of the exit block and recursively adds operand dependencies reachable through PHIs and assignments on the path.
- `compute_ranges`: the top-level path walk that solves PHIs, statements, edge exports, non-null adjustments, and outgoing relations block by block.

`jt_fur_source` is the other notable local type. It subclasses `fur_depend` to register and query relations at the path entry block while evaluating statements as if seen from the path exit. That indirection is what lets path folding reuse the generic `fold_using_range` machinery without changing its interface.

## Control Flow
Construction shares the owning ranger's query state, then swaps in a path-specific relation oracle. `reset_path` requires at least two blocks, copies the path, resets traversal position to the entry end of the reversed vector, clears undefined/cache state, and calls `compute_ranges`.

`compute_ranges` is the main execution loop:
1. Initialize `m_exit_dependencies` either from the caller or by calling `compute_exit_dependencies`.
2. Reset the path oracle to layer over the ranger's relation oracle when `m_resolve` is enabled.
3. Walk blocks from path entry toward exit using `curr_bb` and `move_next`.
4. For each block, call `compute_ranges_in_block`, then `adjust_for_non_null_uses`.
5. Stop at the exit block; optionally dump path oracle and cache state in debug mode.

`compute_ranges_in_block` first imports PHI-edge relations from the previous block, clears cached names defined in the current block, computes PHI results in parallel through `compute_ranges_in_phis`, computes non-PHI dependencies, then if there is a successor on the path:
- resets path relations when traversing a DFS backedge,
- intersects any GORI edge export ranges into the cache,
- records outgoing conditional relations for the chosen successor edge.

PHI handling is split carefully. `ssa_range_in_phi` avoids committing to the cache while reading PHI arguments, because multiple PHIs in a block are conceptually simultaneous. At the path entry it either delegates to the main ranger or unions global values of all PHI arguments. Within the path interior it selects the incoming argument from the predecessor edge and refines it with entry and edge information.

`range_defined_in_block` centralizes local-definition evaluation. For PHIs it calls `ssa_range_in_phi`; for ordinary defs it marks killing defs in the path oracle and folds the defining statement. Pointer results are then refined through `infer_oracle().maybe_adjust_range`.

`range_of_stmt` is relation-aware when `m_resolve` is true. It creates a `jt_fur_source`, folds the statement with `fold_using_range`, and falls back to a varying range if folding fails.

## Dependencies
The file depends heavily on the ranger stack declared in `gimple-range.h`: `gimple_ranger`, relation oracles, inferred non-null information, range folding, edge and block caches, and GORI import/export helpers. It also depends on CFG/SSA services such as PHI iteration, edge lookup, `SSA_NAME_DEF_STMT`, bitmap iteration, and pretty printers for debug output.

## Integration Points
The implementation integrates directly with:
- `gimple_ranger` for path-entry queries and root relations.
- GORI (`gori_ssa`, `gori().edge_range_p`) for dependency discovery and edge-exported ranges.
- `infer_oracle()` for non-null inference adjustments.
- `fold_using_range` / `fold_range` for statement evaluation.
- dump infrastructure via `push_dump_file`, `dump_ranger`, `dump_file`, and `param_threader_debug`.

This file is effectively the bridge between generic ranger machinery and path-based clients such as jump threading.

## Risks
Loop handling is the major sharp edge. The implementation explicitly resets path relations on backedges because the relation engine assumes dominator order; a missed invalidation could make path facts unsound. PHI evaluation is also order-sensitive, which is why the file avoids caching inside `ssa_range_in_phi`. Dependency pruning is another risk: if `compute_exit_dependencies` misses a relevant SSA name, the exit answer can be under-refined. Conversely, enabling `m_resolve` means the path query may incorporate outside-of-path context that needs to stay consistent with the caller's expectations.

## Test/Build Signals
The file contains extensive `dump_file` gated diagnostics through `DEBUG_SOLVER`, `dump`, and `debug`, which is the main built-in validation surface visible in this source. There are no file-local unit tests, but the behavior plugs into the ranger selftest translation unit and debug dump helpers from `gimple-range-trace.cc`.
