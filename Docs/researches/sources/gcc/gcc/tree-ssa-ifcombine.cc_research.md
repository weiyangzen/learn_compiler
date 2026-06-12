# Research: sources/gcc/gcc/tree-ssa-ifcombine.cc

## Purpose
This file implements the GIMPLE SSA `ifcombine` pass, which recognizes short chains of conditional basic blocks and rewrites them into simpler combined conditions. The pass primarily targets logical `&&`/`||` shapes expressed as CFG structure rather than as a single expression, with special handling for bit tests and comparison folding. Its goal is to simplify control flow before later cleanup, reduce redundant branching, and expose more canonical conditions for downstream optimizers.

## Important APIs/Data Structures
- `known_succ_p`, `recognize_if_then_else`, `forwarder_block_to`, and `same_phi_args_p` provide CFG pattern recognition and safety checks for candidate `if` diamonds and chains.
- `bb_no_side_effects_p` rejects intervening blocks that contain side effects, trapping operations, `vdef`s, calls, or possibly undefined SSA uses; this is the main legality filter for non-contiguous combinations.
- `recognize_single_bit_test` and `recognize_bits_test` decode common lowered bit-test idioms from `gcond` plus defining `gassign` chains.
- `ifcombine_replace_cond` is the central rewrite routine. It can move prerequisite statements from inner blocks to the outer condition, convert single-argument PHIs into assignments, canonicalize the replacement condition, force it into GIMPLE form, rewrite potentially undefined overflow operations to defined form, clear flow-sensitive range info, and adjust branch probabilities.
- `ifcombine_ifandif`, `tree_ssa_ifcombine_bb_1`, and `tree_ssa_ifcombine_bb` implement the higher-level matching strategy for `&&` and `||` forms across contiguous and certain non-contiguous conditional chains.
- Pass integration uses `pass_tree_ifcombine`, `pass_data_tree_ifcombine`, `single_pred_before_succ_order`, dominance info, and `TODO_cleanup_cfg` / `TODO_update_ssa`.

## Control Flow
`pass_tree_ifcombine::execute` computes dominators, marks maybe-undef SSA names, and walks basic blocks in reverse single-predecessor-before-successor order so inner conditions are considered after their predecessors. For each block ending in a `gcond`, it calls `tree_ssa_ifcombine_bb`.

`tree_ssa_ifcombine_bb` first confirms the block is an `if-then-else`. It then walks backward through single-predecessor, side-effect-free predecessors, attempting to pair the current inner condition with an outer condition while preserving consistent exit paths and PHI arguments. `tree_ssa_ifcombine_bb_1` classifies the discovered shape as `&&`-like or `||`-like, including cases where one branch goes through an empty forwarder block.

`ifcombine_ifandif` performs the semantic merge. It first blocks risky loop-exit cases where booleanization would hurt niter analysis. It then tries, in order:
- combining two single-bit tests into `name & T == T`,
- combining two bitmask tests into `name & (bits1 | bits2) != 0`,
- combining two comparisons via `maybe_fold_and_comparisons` or `fold_truth_andor_for_ifcombine`,
- as a fallback, building a non-short-circuit `TRUTH_AND_EXPR` when allowed by target/params and when the inner block contains only the condition or a couple of conversion statements.

If a merge succeeds, `ifcombine_replace_cond` rewrites outer and/or inner `gcond`s, relocates dependent statements when needed, resets range information, rewrites potentially UB-producing arithmetic that has lost its original guard, and updates profile probabilities. The pass intentionally leaves dead blocks and CFG cleanup to later passes.

## Dependencies
- GIMPLE and CFG primitives: `gcond`, `gassign`, `gphi`, iterators, SSA operand walkers, CFG edge inspection, dominator queries.
- Folding/canonicalization helpers such as `canonicalize_cond_expr_cond`, `maybe_fold_and_comparisons`, `fold_truth_andor_for_ifcombine`, and `force_gimple_operand_gsi_1`.
- Range/flow-sensitivity maintenance through `reset_flow_sensitive_info` and `reset_flow_sensitive_info_in_bb`.
- UB mitigation helpers such as `gimple_needing_rewrite_undefined` and `rewrite_to_defined_unconditional`.
- Profile maintenance via `profile_probability` and edge probability adjustment logic.
- Target heuristics through `BRANCH_COST` and `param_logical_op_non_short_circuit`.

## Integration Points
- Runs as GCC GIMPLE pass `"ifcombine"` requiring `PROP_cfg | PROP_ssa`.
- Returns `TODO_cleanup_cfg` when changes were made and always requests `TODO_update_ssa` as finish work.
- Prepares CFG patterns for later dead-code elimination and CFG cleanup rather than deleting blocks itself.
- Interacts with loop optimizations by explicitly avoiding some loop-exit rewrites that would make iteration analysis worse.
- Uses dumped diagnostics (`dump_file`, `TDF_DETAILS`) to explain chosen rewrites during compiler debugging.

## Risks
- Correctness depends on strict side-effect, PHI-argument, and dominance checks; a missed corner case could change control-dependent semantics.
- Moving statements outward can expose undefined overflow or stale flow-sensitive range information; the file defends against this, but those rewrites are subtle and easy to regress.
- Non-contiguous combinations rely on preserved exit equivalence through intervening blocks; this logic is intricate and tied to PHI argument identity.
- Profile updates are heuristic in partially known cases, so optimization quality can drift even when semantics remain correct.
- The pass intentionally leaves structural cleanup to later phases, so downstream passes must tolerate temporarily redundant CFG.

## Test/Build Signals
- The pass is self-identifying as `ifcombine` and emits detailed dump messages describing specific transformations such as double-bit-test merges, bits-or-bits merges, and comparison merges.
- Successful execution should typically be visible in GCC tree dumps by one conditional becoming constant and another receiving a folded combined predicate.
- The code includes several internal `gcc_assert` checks around CFG shape, PHI structure, and moved-statement assumptions; checking builds are likely to catch malformed rewrites early.
- Regressions are most likely to surface in SSA verification, CFG cleanup, loop-analysis behavior, or tests covering short-circuit semantics, bit tests, and overflow-sensitive code.
