# Research: sources/gcc/gcc/tree-ssa-loop-ivcanon.cc

## Purpose

This file implements GCC's tree-level induction-variable canonicalization, complete-unrolling, and loop-peeling logic. It identifies loops with known or tightly bounded trip counts, introduces a canonical countdown induction variable when useful, removes redundant exit tests, completely unrolls loops that meet profitability and size heuristics, and peels likely hot iterations in front of a remaining loop when profile-based iteration estimates justify it.

## Important APIs and data structures

- `enum unroll_level`
  Governs how aggressive unrolling may be:
  - `UL_SINGLE_ITER`
  - `UL_NO_GROWTH`
  - `UL_ALL`
- `create_canonical_iv`
  Creates a new loop IV that starts from `niter + 1`, decrements by one, and rewrites the loop exit compare to test against zero.
- `struct loop_size`
  Captures estimated body size and peeling/unrolling effects:
  - `overall`
  - elimination estimates for peeled and last iterations
  - `constant_iv`
  - hot-path counts for pure calls, impure calls, non-call statements, and branches
- `tree_estimate_loop_size`
  Main sizing heuristic used by unrolling and peeling decisions.
- `loops_to_unloop`, `loops_to_unloop_nunroll`, `edges_to_remove`
  Deferred-transformation queues used so unlooping happens after loop-tree traversal, avoiding premature destruction of loop/SCEV state.
- `peeled_loops`
  Bitmap preventing repeated peeling within the same pass execution.
- `canonicalize_loop_induction_variables`
  Per-loop transformation driver.
- `canonicalize_induction_variables`
  Main entry point for the `ivcanon` pass.
- `tree_unroll_loops_completely`
  Main entry for complete-unroll passes.
- `pass_iv_canon`, `pass_complete_unroll`, `pass_complete_unrolli`
  GCC pass registrations for canonicalization and two unroll modes.

## Control flow

The file supports three related pass flows.

For canonical IV creation, `pass_iv_canon::execute` skips trivial functions and calls `canonicalize_induction_variables`. That function:
- estimates loop iteration counts with `estimate_numbers_of_iterations`,
- walks loops from innermost outward,
- invokes `canonicalize_loop_induction_variables` on each loop with conservative settings,
- defers structural loop removal to `unloop_loops`,
- repairs irreducible-region markings and loop-closed SSA when invalidated,
- resets iteration estimates and scalar-evolution state.

`canonicalize_loop_induction_variables` is the central per-loop decision routine. It:
- tries to discover a usable exit edge via `single_exit`,
- asks `number_of_iterations_exit` for a trip count and may-zero condition,
- falls back to `find_loop_niter`, and if configured, brute-force evaluation via `find_loop_niter_by_eval`,
- records discovered bounds for later reuse,
- computes a max-iteration bound with `max_loop_iterations_int`,
- removes provably redundant exits with `remove_redundant_iv_tests`,
- attempts complete unrolling first through `try_unroll_loop_completely`,
- if not unrolled, creates a canonical IV when the trip count is sufficiently known and the exit executes once per iteration,
- optionally tries profile-driven peeling through `try_peel_loop`.

`try_unroll_loop_completely` contains the main complete-unroll heuristic. It:
- derives `n_unroll` either from exact trip count or from a safe upper bound,
- computes a last-iteration edge to cancel when possible using either the canonical exit structure or `loop_edge_to_cancel`,
- rejects oversized cases using `tree_estimate_loop_size` and `estimated_unrolled_size`,
- applies additional heuristics for outer loops, hot-path calls, and branch explosion,
- duplicates the loop body with `gimple_duplicate_loop_body_to_header_edge`,
- edits the final exit condition or marks the latch as unreachable,
- queues the loop in `loops_to_unloop` for later structural cleanup.

`unloop_loops` performs that deferred cleanup. It:
- applies `remove_exits_and_undefined_stmts` based on peeled/unrolled iteration counts,
- calls `unloop`,
- synthesizes an unreachable latch successor block,
- removes obsolete edges from peeled copies using `remove_path`.

For peeling, `try_peel_loop` handles loops that are not fully unrolled. It only peels innermost, speed-optimized, not-already-peeled loops whose iteration count is estimated from profiling or other heuristics. It checks size with `estimated_peeled_sequence_size`, duplicates the body into the preheader, updates loop estimates via `adjust_loop_info_after_peeling`, and records the loop in `peeled_loops`.

For complete-unroll passes, `tree_unroll_loops_completely` drives iterative unrolling. It:
- marks original innermost loops,
- repeatedly refreshes iteration estimates,
- recursively traverses the loop tree via `tree_unroll_loops_completely_1`,
- stops outer-loop processing when inner-loop changes make SSA temporarily stale,
- unloops transformed loops,
- updates SSA, runs VN-based cleanup (`do_rpo_vn`) on affected fathers,
- cleans CFG and repeats until no more progress or `param_max_unroll_iterations` is reached.

`pass_complete_unroll` uses this machinery for general complete unrolling, while `pass_complete_unrolli` wraps it in its own loop-optimizer and SCEV initialization/finalization and focuses on inner loops at higher optimization levels.

## Dependencies

This file depends on GCC loop, scalar-evolution, and CFG-manipulation subsystems:
- Loop analysis/manipulation: `cfgloop.h`, `tree-ssa-loop.h`, `tree-ssa-loop-manip.h`
- Trip-count reasoning: `tree-ssa-loop-niter.h`, `tree-scalar-evolution.h`, `tree-chrec.h`
- SSA and CFG maintenance: `ssa.h`, `tree-into-ssa.h`, `tree-cfg.h`, `tree-cfgcleanup.h`
- GIMPLE construction/folding: `gimple.h`, `gimple-fold.h`, `gimple-iterator.h`, `fold-const.h`
- Profile information and optimization heuristics: `profile.h`
- VN cleanup after duplication: `tree-ssa-sccvn.h`
- Loop-location reporting for dumps: `tree-vectorizer.h`
- Hierarchical discriminator support during duplication: `hierarchical_discriminator.h`

Important external helpers include `create_iv`, `number_of_iterations_exit`, `find_loop_niter`, `find_loop_niter_by_eval`, `gimple_duplicate_loop_body_to_header_edge`, `unloop`, `cleanup_tree_cfg`, `rewrite_into_loop_closed_ssa`, and `update_ssa`.

## Integration points

- Registered passes:
  - `make_pass_iv_canon` for `ivcanon`
  - `make_pass_complete_unroll` for `cunroll`
  - `make_pass_complete_unrolli` for `cunrolli`
- Operates on SSA GIMPLE with loop metadata available.
- Feeds later RTL and tree optimizations by normalizing exit tests to a canonical countdown IV.
- Shares loop bound information with other loop passes through `record_niter_bound` and loop estimate fields.
- Cooperates with CFG cleanup and SSA repair infrastructure after body duplication, exit folding, and unlooping.
- Uses optimization flags and params heavily:
  - `flag_tree_loop_ivcanon`
  - `flag_peel_loops`
  - `flag_cunroll_grow_size`
  - `param_max_completely_peel_times`
  - `param_max_completely_peeled_insns`
  - `param_max_peel_times`
  - `param_max_peel_insns`
  - `param_max_peel_branches`
  - `param_max_unroll_iterations`

## Risks

- This pass mixes exact trip counts, upper bounds, and brute-force evaluation. Any mistake in distinguishing those categories can cause illegal exit removal or wrong complete unrolling.
- SSA and loop metadata are intentionally stale during parts of recursive unrolling. The code relies on deferred unlooping and tightly staged repair; changes here can easily introduce verifier failures.
- Heuristics are highly coupled to code-size and profile assumptions. Small changes can swing compile-time or runtime behavior significantly.
- Exit cancellation and unreachable insertion (`__builtin_unreachable`) are correctness-sensitive because they prune control flow and can expose undefined paths.
- Canonical IV creation rewrites loop-exit conditions. It assumes unsigned modulo-safe equality/inequality behavior and correct identification of the surviving in-loop edge.

## Test/build signals

- Extensive `dump_file` and `TDF_DETAILS` logging documents discovered trip counts, loop bounds, rejection reasons, unroll size estimates, peeling decisions, and canonical-IV insertion.
- The code uses checking assertions around SSA and loop states, for example after canonicalization and during deferred cleanup, so GCC checking builds are important validation signals.
- Success paths often require follow-up maintenance:
  - `rewrite_into_loop_closed_ssa` when loop-closed SSA was invalidated
  - `update_ssa` after duplication/cleanup
  - `cleanup_tree_cfg` after complete unrolling
  - `scev_reset` or full SCEV init/finalize depending on pass mode
- Regression coverage should emphasize:
  - exact-trip and bounded-trip loops,
  - loops with multiple exits,
  - loops proven by brute-force evaluation only,
  - zero-iteration and maybe-zero cases,
  - loops with calls or complex branchy hot paths,
  - peeling-only scenarios driven by profile estimates,
  - nested-loop interactions where inner unrolling blocks immediate outer processing.
