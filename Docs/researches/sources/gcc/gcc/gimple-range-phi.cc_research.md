# Research: sources/gcc/gcc/gimple-range-phi.cc

## Purpose
`gimple-range-phi.cc` implements ranger's PHI-cycle analyzer. It recognizes simple cyclic PHI groups with an initializer and optional modifier, computes a bounded or one-sided range for the cycle, and exports the result into the active `range_query`.

## Important APIs/Data Structures
The file implements:
- `phi_analysis(range_query&)`: a one-shot entry point that constructs a `phi_analyzer`.
- `phi_group`: value object describing one analyzable PHI cycle and its derived range.
- `phi_analyzer`: scanner and classifier that discovers cycle groups and publishes their results.

`phi_group::is_modifier_p` identifies statements like `x = phi_member + const` or `x = const + phi_member`, rejecting cases with two SSA operands. `phi_group::calculate_using_modifier` first tries to exploit relation information from `fold_relations`, then optionally runs bounded iterative folding to detect convergence. `phi_group::refine_using_relation` converts monotonic relations (`LT/LE`, `GT/GE`, `EQ`) into semi-infinite or exact ranges when the type does not wrap.

`phi_analyzer` stores discovered groups in `m_phi_groups` and indexes them by SSA version in `m_tab`. Bitmaps `m_simple` and `m_current` distinguish PHIs that are known non-groups from the currently explored candidate group.

## Control Flow
`phi_analysis` just constructs `phi_analyzer`, whose constructor does the real work:
1. Initialize work vectors, lookup tables, and bitmap obstack storage.
2. Walk every basic block in the current function.
3. For each nonvirtual PHI, call `process_phi`.

`process_phi` performs the group-recognition algorithm:
1. Ignore names already assigned to a group, marked simple, or unsupported by `irange`.
2. Seed `m_work` with the PHI result and traverse reachable PHI arguments.
3. Track candidate group membership in `m_current`.
4. Permit only two kinds of external inputs: constants or SSA names outside the PHI cycle, with at most two external references total.
5. After traversal, classify externals into one initializer and one modifier.
6. If an initializer is symbolic, ask `query.range_on_edge` for the incoming edge-specific range and union it into the initial range.
7. Build a temporary `phi_group` and keep it only if the resulting range is not varying.
8. If successful, assign the group to all members in `m_tab` and call `query.update_range_info` for each SSA name. Otherwise mark the candidate members as simple PHIs.

`calculate_using_modifier` is the most involved inner routine. It derives relation information from the modifier, tries relation-based refinement first, then if needed runs iterative `fold_range` evaluation bounded by the type precision plus one iteration. The iteration intersects each new value with the reaching range of the modifier operand and stops once unions converge.

## Dependencies
The file depends on ranger folding and cache infrastructure (`gimple-range.h`, `gimple-range-cache.h`, `value-range-storage.h`), CFG and SSA traversal (`tree-cfg.h`, PHI iterators), and relation/folding helpers such as `fold_relations`, `fold_range`, and `gimple_range_op_handler`. It also uses target and attribute headers, which reflects that type properties and builtin semantics can matter when computing ranges.

## Integration Points
The key integration path is `query.update_range_info`, which pushes derived group ranges back into the active range engine. The analyzer is therefore an auxiliary precomputation stage for ranger, not an independently scheduled optimization pass. Debug output integrates with GCC's dump infrastructure and prints newly discovered PHI groups plus their initial symbolic edge ranges when `TDF_DETAILS` is active.

## Risks
The implementation is heuristic by design. It rejects cycles with more than one modifier or initializer, rejects non-integer-range-compatible types, and gives up to varying if relation reasoning or limited iteration cannot prove convergence. The iteration cap of `TYPE_PRECISION + 1` keeps compile time bounded but may miss valid patterns. Type wrapping disables relation-based refinement entirely, which is conservative but reduces precision for modular arithmetic loops.

## Test/Build Signals
There are no file-local selftests, but the implementation has detailed dump traces describing discovered groups and their computed ranges. Since it updates range info through the shared `range_query`, downstream ranger clients and dumps are the main observable validation signal.
