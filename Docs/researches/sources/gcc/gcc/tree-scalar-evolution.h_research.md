# Research: sources/gcc/gcc/tree-scalar-evolution.h

## Purpose

`tree-scalar-evolution.h` is the public interface for GCC's scalar-evolution subsystem. It exposes loop trip-count queries, scalar-evolution analysis/instantiation entry points, induction-variable helpers, lifecycle management, and a few small inline helpers that standardize how callers move between loop structure and chrec analysis.

## Important APIs/Data Structures

- `number_of_latch_executions(class loop *)`: returns the computed number of loop-latch executions.
- `get_loop_exit_condition(const class loop *)` and `get_loop_exit_condition(const_edge)`: expose the conditional statement guarding a loop exit when one is available.
- `scev_initialize()`, `scev_initialized_p()`, `scev_reset()`, `scev_reset_htab()`, `scev_finalize()`: create, query, clear, and destroy SCEV analysis state.
- `analyze_scalar_evolution(class loop *, tree)`: core query for symbolic loop evolution.
- `instantiate_scev(edge, class loop *, tree)`: instantiate symbolic chrecs at a CFG edge.
- `resolve_mixers(class loop *, tree, bool *)`: instantiate value-preserving mixer expressions without forcing outer-loop evolution.
- `gather_stats_on_scev_database()`: dump SCEV cache statistics for diagnostics.
- `final_value_replacement_loop(class loop *)`: optimization hook that replaces loop-exit values with computed final expressions when safe.
- `scev_const_prop()`: exported constant-propagation driver built on SCEV reasoning.
- `expression_expensive_p(tree, bool *)`: cost/safety heuristic used before materializing SCEV-derived expressions.
- `simple_iv_with_niters(...)` / `simple_iv(...)`: derive affine induction variables and optional bounds proving when conversion-based IV simplification is valid.
- `iv_can_overflow_p(...)`: overflow query for candidate induction variables.
- `compute_overall_effect_of_inner_loop(class loop *, tree)`: summarize an inner-loop recurrence at an outer-loop boundary.
- `record_nonwrapping_chrec(tree)` / `nonwrapping_chrec_p(tree)`: annotate/query no-wrap chrecs.
- `block_before_loop(loop_p)`: inline helper returning the preheader predecessor block, or CFG entry for the top-level loop.
- `instantiate_parameters(class loop *, tree)`: inline convenience wrapper around `instantiate_scev(loop_preheader_edge(loop), loop, chrec)`.
- `get_chrec_loop(const_tree)`: inline helper that resolves a polynomial chrec's loop owner through `CHREC_VARIABLE`.

## Control Flow

This header does not implement analysis itself, but it defines the intended call sequence for clients:

1. Initialize the subsystem with `scev_initialize()` once loops are in normal form.
2. Query symbolic evolutions with `analyze_scalar_evolution()` and optionally instantiate them with `instantiate_scev()` or `instantiate_parameters()`.
3. Use higher-level helpers such as `number_of_latch_executions()`, `simple_iv()`, `simple_iv_with_niters()`, `iv_can_overflow_p()`, or `final_value_replacement_loop()` depending on the optimization.
4. Reset or finalize analysis state with `scev_reset*()`/`scev_finalize()` when loop or SSA information becomes stale or when the pass is done.

The inline helpers encode two important control-flow conventions: preheader edges are the default instantiation boundary for loop-local symbolic parameters, and the owning loop for a `POLYNOMIAL_CHREC` is recovered from the current function's loop table.

## Dependencies

- Relies on GCC core loop and CFG types: `class loop`, `loop_p`, `basic_block`, `edge`, `const_edge`.
- Exposes APIs returning or consuming GIMPLE trees and statements: `tree`, `gcond`, `affine_iv`.
- Assumes caller context has access to the current function (`cfun`) and loop helpers such as `loop_preheader_edge`, `ENTRY_BLOCK_PTR_FOR_FN`, and `get_loop`.

## Integration Points

- Included by loop-analysis and loop-optimization code that needs trip counts, IV extraction, or symbolic recurrence information.
- Provides the stable surface between clients and the implementation in `tree-scalar-evolution.cc`.
- The inline helpers reduce repeated boilerplate and help keep callers consistent about where SCEV caches are indexed (`block_before_loop`) and how loop parameters are instantiated.

## Risks

- The API surface assumes callers manage lifecycle correctly. Using `analyze_scalar_evolution()` without prior `scev_initialize()` or after CFG/loop invalidation risks stale results.
- `block_before_loop()` falls back to the function entry block when a loop has no preheader edge; callers need to understand that top-level/function-body cases are treated specially.
- `instantiate_parameters()` always uses the loop preheader edge, which is correct for many clients but can be too coarse for consumers that need point-specific instantiation.
- `get_chrec_loop()` assumes the operand is a valid polynomial chrec; misuse by callers would violate the contract.

## Test/Build Signals

- The header itself has a small build surface: include guards, inline helpers, and external declarations only.
- Correctness signals come indirectly from any pass that consumes these APIs; build breakage or signature drift will show up quickly because this header is the shared interface for multiple loop optimizations.
- The separation between declarations here and implementation in `tree-scalar-evolution.cc` makes interface stability and signature matching an important compilation signal.
