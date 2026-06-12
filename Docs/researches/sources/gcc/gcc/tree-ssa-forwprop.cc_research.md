# Research: sources/gcc/gcc/tree-ssa-forwprop.cc

## Purpose
`tree-ssa-forwprop.cc` implements GCC's forward propagation and local GIMPLE combination pass. It pushes defining expressions into uses when that simplifies conditions, memory references, vector operations, aggregate copies, and selected builtin calls, while also performing related cleanup such as simple dead-code elimination and CFG edge pruning.

## Important APIs/data structures
- Lattice support: `static vec<tree> lattice`, `fwprop_set_lattice_val`, `fwprop_invalidate_lattice`, and `fwprop_ssa_val`-style consumers maintain copy/constant equivalences for SSA names.
- Source discovery and cleanup: `get_prop_source_stmt`, `can_propagate_from`, `remove_prop_source_from_use`.
- Comparison/condition folding: `rhs_to_tree`, `combine_cond_expr_cond`, `forward_propagate_into_comparison`, `forward_propagate_into_gimple_cond`.
- Address propagation: `forward_propagate_addr_expr`, `forward_propagate_addr_expr_1`, `tidy_after_forward_propagate_addr`.
- Aggregate and memory rewrites: `optimize_aggr_zeroprop`, `optimize_agr_copyprop`, `do_simple_agr_dse`.
- Builtin simplifiers: `simplify_builtin_memcmp`, `simplify_builtin_memchr`, `simplify_builtin_memcpy_memset`, plus the builtin dispatch in the main walk.
- Vector-sequence recognizer: `_vec_perm_simplify_seq` and helpers that recognize, narrow, and blend `VEC_PERM_EXPR` sequences.
- Pass object: `pass_forwprop`, controlled by `pass_data_forwprop`, `last_p`, and `m_full_walk`.

## Control flow
- `pass_forwprop::execute` computes dominators, initializes the SSA lattice, derives block order, and tracks executable CFG edges so propagation can ignore unreachable regions.
- In each reachable block it first records degenerate PHIs into the lattice, then runs an initial statement walk focused on structural rewrites:
  - propagate `ADDR_EXPR` and some `POINTER_PLUS_EXPR` chains into later memory uses,
  - rewrite complex loads/stores and unsupported vector constructor stores into component-wise operations,
  - collect `VEC_PERM_EXPR` sequences for later narrowing/blending.
- A second walk performs general substitution and iterative simplification:
  - replace SSA uses from the lattice,
  - fold statements with `fold_stmt`,
  - run specialized transforms for comparisons, conditions, rotates, vector permutations, vector constructors, switch statements, builtin calls, aggregate zero/copy propagation, and simple aggregate DSE.
- Changed statements are revisited until stable. The pass also tracks statements that became noreturn calls, dead defs that can be removed later, and EH/abnormal-edge cleanup needs.
- After all blocks, it substitutes propagated values into successor PHI arguments, marks executable outgoing edges, then performs deferred cleanup: simple DCE from a worklist, removal of queued dead defs/statements, noreturn-call fixups, dead EH/abnormal-edge purges, queued switch-edge removals, optional ranger disablement, and `TODO_cleanup_cfg` if CFG changed.

## Dependencies
- Broad dependence on GCC middle-end infrastructure: GIMPLE/SSA APIs, dominators, CFG hooks, tree folding, gimplification, vector utilities, builtin metadata, and DCE helpers.
- Uses `tree-ssa-dce.h` for simple post-transform dead-code cleanup and `tree-ssa-dom.h`, `tree-ssa-strlen.h`, `gimple-range.h`, and vectorizer headers for specialized transformations.
- Builtin simplification depends on target properties such as alignment, mode availability, and `can_store_by_pieces`.
- Several transformations rely on exception analysis (`maybe_clean_or_replace_eh_stmt`, `stmt_can_throw_internal`) and abnormal-edge handling.

## Integration points
- Gated by `flag_tree_forwprop`; the pass requires `PROP_cfg | PROP_ssa`.
- `set_pass_param` exposes two mode switches: whether this instance does a full walk and whether it is the last forwprop instance, the latter enabling `PROP_last_full_fold` and unreachable-block condition rewriting.
- It collaborates with later cleanup/optimization passes by updating SSA equivalences, emitting `TODO_cleanup_cfg`, requesting `TODO_update_address_taken` after some call folds, and invalidating ranger state when a local range query was active.
- Includes and uses `tree-ssa-dse.h`, so simple aggregate DSE and related transformations can reuse shared DSE helpers rather than duplicating store-deletion logic.

## Risks
- This pass mixes many transform families in one file; changes can have broad ripple effects across scalar, aggregate, builtin, and vector optimization paths.
- Correctness depends on SSA single-use checks, domination, EH cleanup, and careful refusal to propagate through volatile, abnormal, trapping, or function-pointer-canonicalization-sensitive cases.
- The executable-edge model intentionally treats irreducible backedges conservatively; altering that logic risks invalid equivalence propagation in partially unreachable regions.
- Deferred cleanup queues (`to_fixup`, `to_remove_defs`, `edges_to_remove`, `simple_dce_worklist`) are essential for preserving iterator and CFG safety during the main walk.
- Some transforms are mode/target dependent, especially vector permutation blending and builtin memory rewrites; unsupported target capabilities correctly force bailouts.

## Test/build signals
- Pass metadata names the pass `"forwprop"` with `TV_TREE_FORWPROP` and required properties `PROP_cfg | PROP_ssa`.
- Source-visible validation hooks include extensive `dump_file` / `TDF_DETAILS` logging for rewritten comparisons, dead stores, vector-permute sequence handling, and noreturn fixups.
- The implementation uses many conservative guards keyed to optimization mode, such as `flag_expensive_optimizations`, `optimize_debug`, `fold_before_rtl_expansion_p`, and `SANITIZE_UNREACHABLE`, which are useful signals for targeted regression coverage.
- Successful transformations frequently schedule `TODO_cleanup_cfg` and sometimes `TODO_update_address_taken`, indicating expected downstream rebuild work in GCC's pass pipeline.
