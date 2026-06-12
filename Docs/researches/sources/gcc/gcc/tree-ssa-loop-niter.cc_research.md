# Research: sources/gcc/gcc/tree-ssa-loop-niter.cc

## Purpose

This file implements GCC’s Tree SSA loop trip-count analysis engine. It computes exact iteration counts for affine exit tests when possible, recognizes a few non-affine bit-manipulation idioms, falls back to bounded brute-force evaluation for simple constant-derived loops, records heuristic and proof-strength iteration bounds on `class loop`, and answers overflow-related questions needed by loop optimizers.

## Important APIs/data structures

- Core local structures:
  - `struct bounds`: GMP-backed lower/upper bounds on a symbolic difference.
  - `struct ilb_data`: callback context for array-index-derived bound inference.
- Expression/value helpers:
  - `split_to_var_and_offset`
  - `expand_simple_operations`
  - `simplify_replace_tree`
  - `simplify_using_initial_conditions`
  - `simplify_using_outer_evolutions`
- Exact trip-count analysis:
  - `number_of_iterations_cond`
  - `number_of_iterations_exit_assumptions`
  - `number_of_iterations_exit`
  - `find_loop_niter`
  - `finite_loop_p`
- Specialized idiom recognizers:
  - `number_of_iterations_popcount`
  - `number_of_iterations_cltz`
  - `number_of_iterations_cltz_complement`
  - `number_of_iterations_bitcount`
- Brute-force fallback:
  - `chain_of_csts_start`
  - `get_base_for`
  - `get_val_for`
  - `loop_niter_by_eval`
  - `find_loop_niter_by_eval`
- Estimate/bound recording:
  - `record_estimate`
  - `record_control_iv`
  - `record_nonwrapping_iv`
  - `infer_loop_bounds_from_array`
  - `infer_loop_bounds_from_pointer_arith`
  - `infer_loop_bounds_from_signedness`
  - `infer_loop_bounds_from_undefined`
  - `discover_iteration_bound_by_body_walk`
  - `maybe_lower_iteration_bound`
  - `estimate_numbers_of_iterations`
- Query/accessor APIs:
  - `estimated_loop_iterations`, `max_loop_iterations`, `likely_max_loop_iterations`
  - statement-execution variants
- Overflow reasoning and cache lifecycle:
  - `nowrap_type_p`
  - `loop_exits_before_overflow`
  - `scev_var_range_cant_overflow`
  - `scev_probably_wraps_p`
  - `free_numbers_of_iterations_estimates`
  - `substitute_in_loop_info`

It also relies on external loop-owned lists such as `loop->bounds` and `loop->control_ivs`, plus loop fields like `nb_iterations`, `nb_iterations_upper_bound`, `estimate_state`, `finite_p`, and warning flags.

## Control flow

The exact analysis path starts in `number_of_iterations_exit_assumptions`. It rejects fake exits and known-infinite loops, requires a final `gcond`, converts the chosen exit edge into a “stay in loop” condition, extracts simple affine IVs for both operands, expands simple SSA definitions, checks whether this is the loop’s only exit, and delegates to `number_of_iterations_cond`. That helper normalizes comparison direction, handles pointer semantics, merges two varying IVs when legal, rejects obviously degenerate loops, computes bounds on the difference of IV bases, and dispatches to operator-specific routines for `!=`, `<`, and `<=`. The result is a `tree_niter_desc` carrying `assumptions`, `may_be_zero`, `niter`, `max`, and control-IV metadata. The caller then folds in extra control-IV assumptions, simplifies with outer evolutions and initial conditions, and returns either an assumption-bearing or unconditional result.

When affine exit reasoning fails, the file has targeted recognizers for bitcount-style loops. It can derive trip counts from repeated `x &= x - 1`, leading-zero, trailing-zero, and complemented variants by mapping the loop body to `popcount`/`clz`/`ctz`-based formulas and adjusting for whether the mutation happens before or after the test.

If no symbolic proof exists, `loop_niter_by_eval` tries brute-force evaluation. It only handles loops where compared values can be traced back to header PHIs through chains of constant-only operations. It then simulates up to `param_max_iterations_to_track` iterations, folding each comparison with constant bases, and returns the first iteration where the stay-in-loop condition fails. There is also a string/memory special case for equality/inequality tests over byte loads driven by a simple IV.

The estimate pipeline starts in `estimate_numbers_of_iterations (loop)`. It is memoized by `loop->estimate_state`, uses measured profile data when reliable, forces computation of exact latch executions if possible, scans all exits for exact niter descriptions and likely-exit probability hints, records each bound with `record_estimate`, stores non-overflowing control IVs, and optionally derives extra bounds from undefined-behavior assumptions such as array bounds, signed overflow, and pointer arithmetic. It then refines loop-level bounds by walking the loop body to combine per-statement bounds and, if every path must hit a statement that is invalid on the last iteration, lowers the final bound by one. Query APIs like `estimated_loop_iterations` and `max_loop_iterations` simply ensure estimates are available and then read the cached loop metadata.

Overflow reasoning is handled separately. `scev_probably_wraps_p` refuses to prove safety for nonconstant steps or undetermined chrecs, but returns non-wrapping when language overflow semantics, value-range facts, loop exit bounds, previously recorded nonwrapping chrecs, or matching control-IV information are sufficient. This feeds both niter soundness and later loop-transform legality checks.

## Dependencies

This implementation depends on a broad slice of GCC middle-end analysis:

- Scalar evolution and IV analysis: `simple_iv`, `simple_iv_with_niters`, `analyze_scalar_evolution`, `instantiate_parameters`, chrec helpers, nonwrapping chrec flags.
- CFG and loop analysis: exits, dominance, `loops_list`, loop bodies, latch/preheader edges, likely exits.
- Tree folding and type semantics: `fold_build*`, `fold_binary`, overflow-warning deferral, integer/pointer type bounds.
- GIMPLE and SSA inspection: condition statements, assignments, PHIs, SSA defs/uses.
- Ranger/range analysis: `get_range_query`, `range_of_expr`, `range_on_edge`, `int_range_max`.
- Data reference analysis: `for_each_index`, array bounds accessors, `tree-data-ref.h`.
- Diagnostics and dumps: `warning_at`, `inform`, `dump_file`, `dump_flags`.
- Profile estimation: `expected_loop_iterations_by_profile`, `profile_probability`, `sreal`.
- GMP-backed arithmetic for symbolic bound calculations via `mpz_t`.

## Integration points

- Loop transforms consume `number_of_iterations_exit` and `find_loop_niter` for exact legality checks.
- Unrolling and IV-canonicalization logic in `tree-ssa-loop-manip.*` depend on the `tree_niter_desc` contract and overflow guarantees produced here.
- Safety reasoning for speculative optimization uses `finite_loop_p`, `nowrap_type_p`, and `scev_probably_wraps_p`.
- Loop metadata recorded here becomes shared state for other passes through `loop->nb_iterations`, `loop->bounds`, and `loop->control_ivs`.
- Diagnostics such as `-Waggressive-loop-optimizations` are emitted from this file when UB-based inferred bounds conflict with exact constant trip counts.

## Risks

- Exact reasoning is only as sound as the overflow model. The file carries many edge-case checks around signed wrap, pointer comparisons, and exits not executed every iteration; regressions here would create wrong-code, not just missed optimization.
- Estimate recording mixes exact exits, profile hints, UB-derived bounds, and path-sensitive body walks into shared loop metadata. Callers that forget the proof strength of a bound can over-trust heuristics.
- The brute-force evaluator is intentionally narrow. Expanding its accepted patterns without equal care for invariants around constants, PHIs, and memory could make it unsound.
- The undefined-behavior-based inference paths are subtle: they distinguish “reliable” every-iteration statements from guesses and also drive warnings. Small dominance mistakes would skew both optimization and diagnostics.
- `substitute_in_loop_info` currently rewrites only `loop->nb_iterations`; other cached bound/control-IV structures are not rewritten, so transforms must understand what remains stale.

## Test/build signals

- The file is instrumented heavily for dumps under `TDF_DETAILS`, including exit analysis traces, inferred bounds, and brute-force proof messages.
- There are explicit diagnostic hooks for `-Waggressive-loop-optimizations`, so compiler warning tests are a direct external signal for this logic.
- Many entry points defer and suppress signed overflow warnings internally, showing the code is meant to run in ordinary optimization builds without polluting diagnostics.
- Memoization via `loop->estimate_state` and explicit cache-free routines indicate repeated pass interactions are expected and should be covered by incremental optimization scenarios, not just single-pass unit behavior.
