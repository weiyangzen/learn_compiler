# Research: sources/gcc/gcc/tree-ssa-reassoc.cc

## Purpose

`tree-ssa-reassoc.cc` implements GCC's GIMPLE SSA reassociation pass. Its job is to restructure associative expressions so later optimizers see simpler, more canonical, and often more profitable forms. The file-level comment defines the pass as a five-stage pipeline: break profitable subtracts into add-plus-negate form, linearize expression trees into operand vectors, eliminate redundant operands and constants, rebuild trees in rank order, and then repropagate negates. In practice the pass also performs range-test simplification, limited inter-basic-block boolean/range folding, factor aggregation into `__builtin_powi`, and some FMA-aware operand ordering.

## Important APIs And Data Structures

`operand_entry` is the core working record for linearized expressions. Each entry carries a ranked operand tree (`op`), a stable sort id (`id`), a repetition count (`count`), and an optional deferred insertion statement (`stmt_to_insert`). The pass stores these entries in an `object_allocator<operand_entry>` and moves them through `vec<operand_entry *>` worklists.

`range_entry` models a boolean/integer range predicate during range-test optimization. It records the tested expression, lower and upper bounds, whether the range is inclusive or inverted (`in_p`), a strict-overflow marker, and indexing links used while merging multiple predicates.

Global pass state is held in a few key structures:

- `reassociate_stats` counts linearizations, eliminations, rewrites, and synthesized powi operations.
- `operand_rank` memoizes computed ranks for `tree` operands.
- `bb_rank` assigns per-basic-block ordering anchors.
- `biased_names` tracks SSA names whose ranks were loop-bias adjusted.
- `plus_negates` remembers negates that should later be folded back into subtract form.
- `reassoc_branch_fixups` records SSA names that need CFG repair after bit-test/range rewrites.

The main externally visible GCC pass interfaces are `execute_reassoc`, the `pass_data_reassoc` descriptor, `pass_reassoc`, and `make_pass_reassoc`.

## Control Flow

Pass execution starts in `pass_reassoc::execute`, which calls `execute_reassoc(insert_powi_p, bias_loop_carried_phi_ranks_p)`. `execute_reassoc` initializes loop/dominance/ranking state with `init_reassoc`, runs `do_reassoc`, then applies cleanup transforms with `repropagate_negates` and `branch_fixup`, and finally releases all pass-local state in `fini_reassoc`.

`do_reassoc` performs two CFG traversals:

- A dominator walk applies `break_up_subtract_bb` before reassociation so subtract chains can become reassociable add chains.
- A post-dominator walk calls `reassociate_bb` so local expression rewriting happens after inter-block range opportunities are discoverable from trailing control-flow structure.

`reassociate_bb` is the main per-block worker. It first gives the block terminator to `maybe_optimize_range_tests`, then scans statements backward. For each eligible binary GIMPLE assignment with an associative tree code, it:

1. Marks the statement visited.
2. Calls `linearize_expr_tree` to flatten the expression into `operand_entry` records.
3. Sorts operands with `sort_by_operand_rank`.
4. Simplifies the vector via `optimize_ops_list`.
5. Tries higher-level rewrites such as `undistribute_ops_list`, `undistribute_bitref_for_vector`, `transform_add_to_multiply`, vector condition simplification, range-test optimization, `attempt_builtin_copysign`, and `attempt_builtin_powi`.
6. Rebuilds the expression either as a copy, as a simpler multiply, as a serial tree via `rewrite_expr_tree`, or as a wider parallel tree via `rewrite_expr_tree_parallel`.
7. Optionally emits a trailing negate if a `-1` factor was peeled off.

Ranking is central to the rewrite quality. `get_rank` memoizes an SSA name's rank from its defining statement. PHIs are handled by `phi_rank`, and loop-carried accumulator PHIs can get `PHI_LOOP_BIAS` so reductions keep the accumulator late in the chain. `propagate_bias_p` and `propagate_rank` preserve that bias only where single-use propagation makes sense.

Range optimization has its own subpipeline. `init_range_entry` extracts normalized range metadata from SSA comparisons or terminal conditions. `optimize_range_tests` and helpers such as `update_range_test`, `optimize_range_tests_xor`, `optimize_range_tests_diff`, and `optimize_range_tests_to_bit_test` combine comparisons into compact unsigned range checks or bit tests. `maybe_optimize_range_tests` extends this across a linear chain of basic blocks when `no_side_effect_bb` proves the interior blocks are safe to restructure.

At the end, `repropagate_negates` tries to turn surviving `x + (-y)` patterns back into subtracts, and `branch_fixup` repairs CFG shape for specific bit-test rewrites by splitting blocks, inserting a conditional branch, and synthesizing a PHI merge.

## Dependencies

This file is tightly coupled to GCC middle-end infrastructure. It depends on:

- GIMPLE/SSA IR support from headers such as `gimple.h`, `ssa.h`, `tree-ssa.h`, `gimple-iterator.h`, and `gimple-fold.h`.
- CFG, dominance, and loop analysis from `tree-cfg.h`, `cfganal.h`, `cfgloop.h`, and `tree-ssa-loop.h`.
- Tree folding and type/value reasoning from `fold-const.h`, `stor-layout.h`, `gimple-range.h`, and `tree-ssa-math-opts.h`.
- Target-specific scheduling hooks for reassociation width and FMA decisions through `target.h` and `internal-fn.h`.
- Pass registration infrastructure via `tree-pass.h`.

The implementation assumes GCC helpers such as `fold_binary`, `force_gimple_operand_gsi`, `single_imm_use`, `stmt_could_throw_p`, `dominated_by_p`, `direct_internal_fn_supported_p`, and `statistics_counter_event` are available and semantically stable.

## Integration Points

The pass is registered as the `"reassoc"` GIMPLE pass with required properties `PROP_cfg | PROP_ssa` and finish-time action `TODO_update_ssa_only_virtuals`. Its gate is `flag_tree_reassoc`, so it only runs when reassociation is enabled.

There are two operational modes exposed through `pass_reassoc::set_pass_param`:

- Normal reassociation mode, which biases loop-carried PHIs.
- A later powi-generating mode, where `insert_powi_p` is enabled and loop-carried biasing is disabled.

Within the optimizer pipeline, this pass is meant to feed later constant folding, redundancy elimination, vectorization/FMA formation, and CFG cleanup. The return value from `execute_reassoc` propagates `TODO_cleanup_cfg` when inter-block condition rewriting simplified a branch to constant truth.

The header-backed helpers in this file, especially `init_range_entry` and `no_side_effect_bb`, also act as utility entry points for code that needs the same GIMPLE range-shape reasoning without duplicating the local logic.

## Risks

- Correctness depends heavily on dominance, single-use, and exception behavior. The pass explicitly rejects abnormal PHIs, maybe-undef SSA names, and `asm goto` outputs because they do not provide safe insertion or movement points.
- Floating-point rewrites are guarded by flags such as `flag_associative_math`, `HONOR_SNANS`, `HONOR_SIGNED_ZEROS`, and unsafe-math checks. A missed guard here would silently change semantics.
- Inter-basic-block range merging is delicate. `maybe_optimize_range_tests` and `update_range_test` include special handling for strict-overflow warnings and for rewriting statements that could otherwise expose undefined signed overflow.
- The pass mutates SSA graphs while walking them. Helpers like `make_new_ssa_for_def`, `propagate_op_to_single_use`, `reassoc_remove_stmt`, and `remove_visited_stmt_chain` exist specifically to keep uses, debug statements, and UIDs consistent. Regressions here would likely appear as invalid SSA or unstable dumps.
- CFG repair is intentionally deferred through `reassoc_branch_fixups`. Forgetting the fixup step would leave structurally inconsistent control flow after certain bit-test optimizations.

## Test/Build Signals

- The pass self-reports counters through `statistics_counter_event`, which provides a runtime signal for how often linearization, elimination, and powi creation occurred.
- Detailed diagnostics are available through `dump_file`/`TDF_DETAILS` paths such as rank dumps, equivalence rewrites, and range-test rewrites. Those dumps are the clearest built-in observability mechanism for pass behavior.
- Pass wiring is explicit in `pass_data_reassoc`: it requires CFG+SSA, preserves most properties, and requests `TODO_update_ssa_only_virtuals` plus optional `TODO_cleanup_cfg` from `execute_reassoc`.
- Build-time coupling is high: the file includes a large set of GCC middle-end headers and uses many internal helpers. Breakage in surrounding SSA, CFG, loop, or fold APIs would surface quickly at compile time.
- The presence of specialized guards for vector conditions, FMA support, and `__builtin_powi` insertion suggests regression tests need broad coverage across integer, floating-point, vector, loop-reduction, and control-flow-heavy cases rather than simple algebraic identities alone.
