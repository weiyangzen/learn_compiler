# Research: sources/gcc/gcc/tree-scalar-evolution.cc

## Purpose

`tree-scalar-evolution.cc` implements GCC's scalar evolution (SCEV) analysis for loops. It models SSA names as chains of recurrences (`POLYNOMIAL_CHREC`, peeled chrecs, symbolic parameters), computes loop trip counts, instantiates symbolic evolutions across loop boundaries, derives affine induction variables, and supports consumers such as loop optimization, final-value replacement, overflow reasoning, and selected constant-propagation decisions.

## Important APIs/Data Structures

- `analyze_scalar_evolution(loop, tree)`: public entry point that returns the symbolic scalar evolution of an expression with respect to a loop.
- `number_of_latch_executions(loop)`: computes and caches the loop trip count approximation used by many loop optimizations.
- `instantiate_scev(edge, loop, tree)` and inline `instantiate_parameters()` from the header: replace symbolic names in a chrec with values valid at a specific CFG point.
- `resolve_mixers(loop, tree, bool *)`: instantiates without forcing outer-loop evolution, used for "mixer" expressions that should remain value-preserving rather than shape-preserving.
- `simple_iv_with_niters()` / `simple_iv()`: derive affine IV `(base, step)` descriptions and track whether overflow is provably impossible.
- `compute_overall_effect_of_inner_loop(loop, tree)`: collapses an inner-loop evolution into its net effect at an outer loop.
- `final_value_replacement_loop(loop)`: replaces loop-exit PHIs with computed final values when SCEV can prove a cheap equivalent expression.
- `expression_expensive_p(tree, bool *)`: heuristic used to reject final-value replacements or SCEV constant propagation when expanded expressions would be too costly or risky.
- `record_nonwrapping_chrec()` / `nonwrapping_chrec_p()`: annotate/query nonwrapping polynomial chrecs.
- `scev_initialize()`, `scev_reset_htab()`, `scev_reset()`, `scev_finalize()`: lifecycle management for the analysis cache.
- `scev_info_str` and `scalar_evolution_info`: the persistent per-function cache keyed by SSA name version plus "instantiated below" block.
- `instantiate_cache_type` and `global_cache`: a temporary recursion/instantiation cache that avoids exponential blowups and infinite recursion during analysis and instantiation.
- `scev_dfs`: DFS engine for translating loop-closed SSA cycles into recurrence form by following assignments, PHIs, inner loops, and condition PHIs.

## Control Flow

The main analysis path starts in `analyze_scalar_evolution()`. It checks the persistent cache for the queried SSA name or expression, creates a temporary `global_cache` if needed, and dispatches to `analyze_scalar_evolution_1()` when the result is not cached yet.

`analyze_scalar_evolution_1()` distinguishes three major cases:

- Non-SSA or out-of-loop definitions are interpreted directly or kept symbolic.
- Definitions in an inner loop are recursively analyzed in that inner loop, then collapsed outward through `compute_overall_effect_of_inner_loop()`.
- Definitions in the current loop are interpreted from their defining statement:
  - `GIMPLE_ASSIGN` goes through `interpret_gimple_assign()` and then `interpret_rhs_expr()`, which recognize arithmetic, conversions, pointer arithmetic, some bitwise forms, and selected narrowing/widening idioms.
  - loop PHIs are handled by `interpret_loop_phi()`, which uses `scev_dfs` to walk the strongly connected recurrence and derive affine or higher-order chrecs.
  - condition PHIs are merged with `interpret_condition_phi()`.

`scev_dfs` is the core recurrence builder. `follow_ssa_edge_expr()` recursively chases SSA definitions, short-circuits when it returns to the analyzed loop PHI, merges condition-PHI branches, treats inner loops as summarized statements through `follow_ssa_edge_inner_loop_phi()`, and enforces `param_scev_max_expr_complexity` to cap compile-time explosion. `add_to_evolution()` and `add_to_evolution_1()` then convert discovered backedge updates into polynomial chrec structure.

Instantiation is a separate recursive pipeline rooted at `instantiate_scev()`. `instantiate_scev_r()` pattern-matches the current tree node type and delegates to specialized helpers for SSA names, polynomial chrecs, binary arithmetic, conversions, and negation/bit-not forms. `instantiate_scev_name()` uses dominator checks plus the temporary cache to avoid recursive re-instantiation and to preserve symbolic names when definitions remain outside the valid region. This is where loop-closed PHIs, default defs, and nested-loop boundaries are handled carefully.

Trip-count analysis in `number_of_latch_executions()` queries `number_of_iterations_exit()` for the loop's single exit and normalizes the result, including `may_be_zero` handling through conditional expressions when needed. Higher-level consumers such as `simple_iv_with_niters()` and `iv_can_overflow_p()` build on those trip-counts plus range information to decide whether affine IV transformations are sound.

`final_value_replacement_loop()` is the most visible optimization consumer inside this file. It obtains an exact trip count, scans loop-exit PHIs, asks SCEV for each exiting definition, optionally recognizes special bitwise induction patterns that are not polynomially expressible, rejects results that still contain loop-varying chrecs or are too expensive, and then inserts replacement statements before the exit while leaving caches structurally safe.

## Dependencies

- Loop and CFG infrastructure: `class loop`, loop nesting utilities, exit-edge helpers, dominance queries, preheaders, loop-closed SSA.
- SSA/GIMPLE IR: PHI inspection, statement kind dispatch, `SSA_NAME_DEF_STMT`, `gassign`, `gphi`, generic tree expression manipulation.
- Chrec utilities provided elsewhere in GCC: `build_polynomial_chrec`, `chrec_apply`, `chrec_fold_plus/minus/multiply`, `chrec_convert`, `chrec_merge`, `tree_does_not_contain_chrecs`, `chrec_contains_symbols_defined_in_loop`.
- Trip-count and loop reasoning helpers such as `number_of_iterations_exit`, `get_max_loop_iterations`, and `free_numbers_of_iterations_estimates`.
- Range-query/value-range infrastructure for overflow analysis in `iv_can_overflow_p()`.
- Folding and simplification helpers such as `fold_build*`, `follow_copies_to_constant`, `simplify_using_initial_conditions`, and `force_gimple_operand`.
- Target/backend cost hooks for `expression_expensive_p()`, especially builtin/optab checks for popcount/clz/ctz.
- Pattern helpers declared externally for bitwise induction recognition: `gimple_bitwise_induction_p` and `gimple_bitop_with_inv_p`.

## Integration Points

- Exported through `tree-scalar-evolution.h` to loop optimizers, IV analysis, niter analysis, and final-value-replacement clients.
- Stores per-loop trip-count results in `loop->nb_iterations`, so callers must respect initialization/reset/finalization boundaries.
- Uses loop preheaders and dominator structure heavily; callers need normal loop form (`LOOPS_NORMAL`) before initialization.
- Supports dump-based diagnostics (`TDF_SCEV`, `TDF_STATS`, `TDF_DETAILS`) for compiler developers.
- Cooperates with other GCC analyses through range queries, loop-exit analyzers, and generic expression simplifiers.

## Risks

- Precision is intentionally conservative. Unsupported expressions or path complexity beyond `param_scev_max_expr_complexity` / `param_scev_max_expr_size` degrade to `chrec_dont_know`.
- Recursive symbolic instantiation can easily become exponential; the file relies on both persistent and temporary caches plus explicit shortcuts for repeated operands to stay tractable.
- Signed overflow and narrowing/widening conversions are a correctness hazard. Several helpers explicitly avoid folding unless they can prove value preservation or no-wrap behavior.
- The analysis assumes reducible loop structure for many cases. Backedges in irreducible regions are treated conservatively, especially in condition PHIs.
- Final-value replacement can extend SSA live ranges or move computations out of loops; the file rejects abnormal SSA names and expensive or trapping expressions to reduce the risk of semantic regressions.
- Bitwise induction handling is intentionally special-cased because standard polynomial SCEV cannot represent those recurrences; those recognizers are therefore an extra correctness surface.

## Test/Build Signals

- `scev_initialize()` asserts that loops are already in normal form and resets cached `loop->nb_iterations`.
- Extensive `dump_file` tracing exists for SCEV retrieval, setting, chrec classification, loop-exit discovery, nonwrap marking, and final-value replacement decisions.
- Internal counters (`nb_set_scev`, `nb_get_scev`) and `gather_stats_on_scev_database()` expose cache behavior and chrec-shape statistics for debugging/perf analysis.
- Many conservative early exits and `gcc_assert`/`gcc_checking_assert` checks act as build-time validation for invariants such as type-range consistency and pass preconditions.
- No standalone tests are embedded in the file; validation is expected to come from GCC loop-optimization, niter-analysis, IV, and profile-guided tests that exercise these exported APIs.
