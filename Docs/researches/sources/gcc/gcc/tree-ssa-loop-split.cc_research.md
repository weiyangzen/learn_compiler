# Research: sources/gcc/gcc/tree-ssa-loop-split.cc

## Purpose
This file implements two distinct tree-SSA loop-splitting transforms:
- iteration-space splitting, where a loop is cut into two consecutive loops around a computable boundary inside the iteration domain
- semi-invariant-condition splitting, where one branch becomes stable after some iteration and the loop transitions into a cloned second loop specialized for that stable branch

Both transforms aim to simplify control flow and expose cleaner loops for later optimization.

## Important APIs/data structures
The iteration-space path is built around:
- `split_at_bb_p`
- `easy_exit_values`
- `patch_loop_exit`
- `split_loop`

These use `affine_iv` and `tree_niter_desc` from `tree-ssa-loop.h` to match a loop-internal conditional against the loop exit induction behavior.

The semi-invariant path is built around:
- `split_info`
- `find_vdef_in_loop`
- `find_control_dep_blocks`
- `stmt_semi_invariant_p` and helpers
- `get_cond_invariant_branch`
- `compute_added_num_insns`
- `get_cond_branch_to_split_loop`
- `do_split_loop_on_cond`
- `split_loop_on_cond`

`split_info` caches loop basic blocks, memory-writing statements, and computed control-dependence sets so semi-invariance checks do not repeatedly recompute expensive facts.

## Control flow
`tree_ssa_split_loops` is the top-level driver. It requires initialized SCEV, computes post-dominators, clears loop/block aux fields, and then scans loops from innermost outward.

For classic iteration-space splitting, `split_loop`:
1. Requires a single-exit loop with an empty latch and easy exit values.
2. Computes the loop iteration descriptor with `number_of_iterations_exit`.
3. Scans loop basic blocks for a guard recognized by `split_at_bb_p`.
4. Requires compatible induction-variable direction/step between the guard and the loop exit.
5. Versions the loop with `loop_version`.
6. Connects the old and cloned loops, fixes PHIs and profile probabilities, computes a new bound for the first loop, and patches the first loop exit to stop at the split boundary.
7. Rewrites the original guard and the cloned copy to constant true/false so each loop keeps only its relevant half of the iteration space.

For semi-invariant condition splitting, `split_loop_on_cond`:
1. Builds a `split_info` cache and scans loop-local conditional blocks.
2. Uses dataflow, memory-clobber, and control-dependence analysis to decide whether one branch becomes stable after some iteration.
3. Checks branch profitability using profile probability and estimated added instruction count.
4. Clones the loop with `loop_version`.
5. Replaces the condition in the cloned loop with a constant corresponding to the invariant branch.
6. Inserts a new conditional on the original loop latch path that transfers execution from the first loop into the cloned second loop once the invariant state is reached.

If any split occurs, the driver rewrites into loop-closed SSA and requests CFG cleanup.

## Dependencies
This file relies on:
- loop iteration analysis and scalar evolution (`tree-ssa-loop-niter.h`, `tree-scalar-evolution.h`)
- loop cloning/manipulation (`tree-ssa-loop-manip.h`)
- SSA and loop-closed SSA repair (`tree-into-ssa.h`, `ssa.h`)
- dominance and post-dominance
- CFG cleanup and edge manipulation (`tree-cfgcleanup.h`, `cfghooks.h`)
- value-range and folding helpers for handling comparisons and equality special cases
- alias/clobber reasoning for semi-invariant memory-load checks

## Integration points
The pass is registered as `lsplit` via `make_pass_loop_split` and gated by `flag_split_loops`. It integrates directly with `loop_version`, PHI connection helpers, loop probability repair, and later SSA cleanup. The transforms are designed to expose simpler loops to later passes such as unswitching, vectorization, and unrolling by isolating stable regions of iteration space or stable branch behavior.

## Risks
This is a legality-sensitive pass. The classic split path depends on exact affine-IV matching, no-overflow reasoning, single-exit structure, and easy-to-compute exit PHI values. The helper `find_or_create_guard_phi` is explicitly unfinished and currently only succeeds when the guard IV is already defined by a loop-header PHI, which narrows applicability. The semi-invariant path is more ambitious and relies on cached memory-clobber and control-dependence reasoning; mistakes there could misclassify a variant branch as stable. The pass also deliberately limits itself to the first opportunity per loop and rejects transformations whose code-size growth exceeds configured thresholds.

## Test/build signals
`execute` returns early when there is no real loop nest and otherwise runs only when `flag_split_loops != 0`. The driver asserts that SCEV is initialized, computes/free post-dominators explicitly, and returns `TODO_cleanup_cfg` only after calling `rewrite_into_loop_closed_ssa (NULL, TODO_update_ssa)` on changed functions. Dump hooks report optimized locations such as `"loop split"` and `"loop split on semi-invariant condition"`, which are likely the primary regression signal for this file.
