# Research: sources/gcc/gcc/tree-ssa-loop-prefetch.cc

## Purpose
This file implements the tree-SSA array prefetching pass. Its goal is to analyze loop memory references, estimate reuse and profitability, optionally unroll loops to match prefetch cadence, and then insert `__builtin_prefetch` calls and nontemporal-store markings where the target and heuristics indicate a benefit.

## Important APIs/data structures
The core state carriers are `mem_ref_group` and `mem_ref`.

`mem_ref_group` clusters references by base and step so reuse analysis can reason about accesses likely to touch the same cache lines.

`mem_ref` stores the per-reference optimization state, including:
- originating `gimple *stmt`
- access base/step information
- read/write direction
- `prefetch_mod`
- `prefetch_before`
- `issue_prefetch_p`
- locality/nontemporal metadata used when building the builtin call

Key routines include:
- `gather_memory_references` and `gather_memory_references_ref`
- `prune_by_reuse`, `prune_group_by_reuse`, `prune_ref_by_self_reuse`, `prune_ref_by_group_reuse`
- `should_issue_prefetch_p`
- `determine_unroll_factor`
- `estimate_prefetch_count`
- `schedule_prefetches`
- `issue_prefetches` / `issue_prefetch_ref`
- `mark_nontemporal_stores`
- `loop_prefetch_arrays`
- `tree_ssa_prefetch_arrays`

## Control flow
The pass runs from `tree_ssa_prefetch_arrays`, which first checks target support and cache-line parameters, synthesizes `__builtin_prefetch` if needed, and then visits loops from innermost outward.

For each loop, `loop_prefetch_arrays` executes a staged pipeline:
1. Reject cold/size-optimized loops and estimate loop execution time and trip count.
2. Apply the trip-count-to-prefetch-distance heuristic.
3. Gather memory references and reject loops with unreasonable memory-reference volume.
4. Run reuse pruning to shrink or discard candidates based on self-reuse and inter-reference reuse.
5. Analyze loop-nest reuse and determine an unroll factor consistent with profitability and legality.
6. Estimate prefetch count and reject loops whose instruction-to-prefetch ratio is too small.
7. Mark eligible nontemporal stores.
8. Schedule actual prefetches under the simultaneous-prefetch-slot budget.
9. Unroll the loop if needed.
10. Emit the builtin prefetch calls.

The top-level pass then performs loop-closed SSA repair for virtuals if nontemporal-store rewriting created that need, resets SCEV after unrolling, and requests CFG cleanup when structure changed.

## Dependencies
This pass depends on a wide cross-section of GCC loop infrastructure:
- target hooks (`targetm.have_prefetch`)
- scalar evolution and iteration analysis (`tree-ssa-loop-niter.h`, `tree-scalar-evolution.h`)
- loop manipulation and unrolling (`tree-ssa-loop-manip.h`)
- data-reference analysis (`tree-data-ref.h`)
- SSA maintenance (`tree-into-ssa.h`, `ssa.h`)
- instruction-cost estimation (`estimate_num_insns`, `eni_time_weights`, `eni_size_weights`)
- target/cache parameters exposed through `param_*`

It also relies on target-independent and target-specific prefetch heuristics encoded through macros such as `PREFETCH_BLOCK`, `HAVE_FORWARD_PREFETCH`, and `TRIP_COUNT_TO_AHEAD_RATIO`.

## Integration points
The pass is exposed as `make_pass_loop_prefetch` and gated by `flag_prefetch_loop_arrays`. It integrates tightly with loop unrolling, loop-closed SSA maintenance, and backend prefetch support. It also affects later optimization stages by inserting builtin calls, changing store access hints to nontemporal, and potentially scaling loop structure through `tree_unroll_loop`.

## Risks
The implementation is heavily heuristic-driven. Wrong target parameters or poor cost modeling can over-prefetch, under-prefetch, or add code size without runtime gain. Several comments document current limits: user-inserted prefetches are effectively ignored, peeling for boundary iterations is still TODO, and some reuse computations are quadratic enough that the pass imposes explicit per-loop reference limits. Non-constant strides are treated conservatively, and the pass refuses some profitable-looking cases rather than risk unsound or noisy transformations.

## Test/build signals
The pass advertises itself as `aprefetch`, requires CFG+SSA, and only runs when `flag_prefetch_loop_arrays > 0`. `execute` rejects trivial loop nests and warns once if `PREFETCH_BLOCK` is not a power of two. Successful transformations can trigger `TODO_cleanup_cfg`, `rewrite_into_loop_closed_ssa (NULL, TODO_update_ssa_only_virtuals)`, and `scev_reset()`. Internal instrumentation uses `dbg_cnt (prefetch)` and detailed dump output, which are strong signals that this pass is meant to be regression-tested through optimization dumps and loop-transform behavior rather than through standalone unit tests.
