# Research: sources/gcc/gcc/tree-ssa-loop-niter.h

## Purpose

This header declares the loop iteration analysis and estimation interface for GCC Tree SSA loops. It exposes exact trip-count queries, assumption-carrying exit analysis, heuristic/upper-bound estimation entry points, overflow reasoning helpers, and cache maintenance hooks for loop iteration metadata stored on `class loop`.

## Important APIs/data structures

- Expression simplification helpers:
  - `expand_simple_operations`
  - `simplify_using_initial_conditions`
  - `simplify_replace_tree`
- Exact/assumption-bearing trip count analysis:
  - `loop_only_exit_p`
  - `number_of_iterations_exit`
  - `number_of_iterations_exit_assumptions`
  - `find_loop_niter`
  - `finite_loop_p`
  - `loop_niter_by_eval`
  - `find_loop_niter_by_eval`
- Cached estimate/upper-bound APIs:
  - `estimated_loop_iterations`, `max_loop_iterations`, `likely_max_loop_iterations`
  - `_int` convenience variants
  - `estimated_stmt_executions`, `max_stmt_executions`, `likely_max_stmt_executions`
  - `estimate_numbers_of_iterations`
- Structural reasoning helpers:
  - `stmt_dominates_stmt_p`
  - `nowrap_type_p`
  - `scev_probably_wraps_p`
- Cache lifecycle:
  - `free_numbers_of_iterations_estimates`
  - `substitute_in_loop_info`

The header relies on `class tree_niter_desc`, `class loop`, `widest_int`, `gcond`, `gimple`, and `tree`.

## Control flow

The declarations expose a layered workflow. A pass can ask for exact exit-based niter facts with `number_of_iterations_exit`; if assumptions are acceptable, it uses `number_of_iterations_exit_assumptions`. If exact reasoning fails, it can ask for brute-force evaluation via `loop_niter_by_eval` or more general estimates via `estimate_numbers_of_iterations` and the cached accessor family.

The API also shows a maintenance workflow: transforms that rewrite loop expressions can call `substitute_in_loop_info`, and passes invalidating loop reasoning can flush cached bounds/control-IV data with `free_numbers_of_iterations_estimates`.

## Dependencies

- Scalar evolution and affine-IV reasoning through `tree_niter_desc` and `scev_probably_wraps_p`.
- Loop CFG and dominance queries through `class loop`, exits, and `stmt_dominates_stmt_p`.
- Wide integer infrastructure for representing conservative bounds.
- GIMPLE condition statements for exit analysis and assumption reporting.

The header is designed to be consumed by loop transforms such as unrolling and by passes that need profile-style iteration estimates.

## Integration points

- `tree-ssa-loop-manip.*` uses the exact exit-analysis APIs when deciding whether a loop can be unrolled and when constructing unrolled-loop exit logic.
- Passes doing safety checks around scalar evolution can use `nowrap_type_p` and `scev_probably_wraps_p`.
- Loop-estimate consumers can use either exact trip counts or upper bounds without knowing how those were derived internally.
- `substitute_in_loop_info` supports transforms that rewrite SSA names but want to preserve cached loop facts in-place.

## Risks

- The interface mixes exact facts, assumption-bearing facts, and heuristics; callers must choose the right function and not treat an estimate as a proof.
- Several APIs expose cached loop metadata indirectly, so callers must invalidate or substitute correctly after CFG/SSA rewrites.
- `_int` convenience helpers silently lose information when bounds do not fit `HOST_WIDE_INT`, so callers that need precision must use the `widest_int` forms.
- `scev_probably_wraps_p` is easy to misuse because its return convention is inverted from many “is safe” predicates: `false` means proven non-wrapping.

## Test/build signals

- Separate exact, likely, and estimated query families indicate the implementation distinguishes proof-strength, which is important for optimizer correctness tests.
- The presence of cache free/substitution hooks implies repeated recomputation and invalidation are expected in normal optimization pipelines.
- Exposure of both function-level and loop-level `estimate_numbers_of_iterations` suggests passes may test or rebuild iteration metadata incrementally.
