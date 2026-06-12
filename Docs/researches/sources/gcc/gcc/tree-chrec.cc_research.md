# Research: sources/gcc/gcc/tree-chrec.cc

## Purpose
`tree-chrec.cc` implements GCC's chain-of-recurrence algebra and analysis. It folds recurrence expressions, evaluates them at specific iteration counts, converts them across types with overflow-aware rules, and answers structural questions used by scalar evolution, loop trip-count estimation, and IV optimization.

## Important APIs/data structures
- Core folding routines: `chrec_fold_plus`, `chrec_fold_minus`, `chrec_fold_multiply` with helpers `chrec_fold_plus_poly_poly`, `chrec_fold_multiply_poly_poly`, `chrec_fold_plus_1`, and `chrec_fold_automatically_generated_operands`.
- Evaluation/application: `tree_fold_binomial`, `chrec_evaluate`, `chrec_apply`, `chrec_apply_map`.
- Structure manipulation: `chrec_replace_initial_condition`, `initial_condition`, `hide_evolution_in_other_loops_than_loop`, `evolution_part_in_loop_num`, `initial_condition_in_loop_num`, `reset_evolution_in_loop`, `chrec_merge`.
- Structural observers: `is_multivariate_chrec`, `chrec_contains_symbols`, `chrec_contains_symbols_defined_in_loop`, `chrec_contains_undetermined`, `tree_contains_chrecs`, `evolution_function_is_invariant_p`, `evolution_function_is_affine_multivariate_p`, `evolution_function_is_univariate_p`, `nb_vars_in_chrec`, `eq_evolutions_p`, `scev_direction`, `scev_is_linear_expression`, `evolution_function_right_is_integer_cst`.
- Conversion logic: `convert_affine_scev`, `chrec_convert_rhs`, `chrec_convert`, `chrec_convert_aggressive`, with the internal worker `chrec_convert_1`.
- Key data model assumptions: `POLYNOMIAL_CHREC` trees encode `{base, +, step}_loop`, and special nodes like `chrec_dont_know`/`chrec_known` are propagated conservatively.

## Control flow
Folding follows a layered dispatch:
- `chrec_fold_plus`/`minus`/`multiply` normalize trivial zero/one cases and generated sentinels first.
- `chrec_fold_plus_1` and `chrec_fold_multiply` then dispatch by operand shape: polynomial vs non-polynomial, conversions, or plain trees.
- For polynomial-polynomial operations, the code reasons about loop nesting:
  - if one recurrence is invariant with respect to the other's loop, it embeds one inside the other;
  - if both belong to the same loop, it combines left/right parts algebraically;
  - if loops are unrelated and GCC is not in loop-closed SSA, it degrades to `chrec_dont_know`.

Application/evaluation flow:
- `chrec_apply` is the main evaluator. It rejects unknown/symbol-defined-in-loop inputs, logs to SCEV dumps when enabled, and handles several cases:
  - affine recurrence in the target loop: compute `base + step*x`, with unsigned detours to avoid undefined signed overflow;
  - affine recurrence in another loop: recursively apply to both subparts;
  - higher-order recurrences with positive constant iteration counts: fall back to `chrec_evaluate`, which uses Newton interpolation and `tree_fold_binomial`;
  - conversions: recurse under the cast.
- `chrec_apply_map` repeatedly applies `chrec_apply` using a loop-number-indexed induction map.

Structure observers are mostly recursive tree walks with visited sets to avoid cycles:
- `chrec_contains_symbols` flags SSA names, decls, poly-int constants, or outer-loop recurrences as symbolic.
- `chrec_contains_symbols_defined_in_loop` traces SSA defs to their defining loops.
- `tree_contains_chrecs` estimates expression size while scanning for embedded chrecs.
- Invariance, multivariate, affine-multivariate, and linear-expression predicates recursively inspect recurrence shape and operator kinds.

Conversion flow is the most subtle part:
- `convert_affine_scev` attempts to push a type conversion into affine `(base, step)` components. It computes whether it must prove source or result non-overflow, uses `scev_probably_wraps_p` checks, sign-extends unsigned steps when widening, and rejects any path that would violate overflow semantics.
- `chrec_convert_1` uses that affine conversion first. If it fails, it falls back to preserving the cast outside the recurrence, but still performs canonicalizing rewrites for some plus/minus or narrowing/unsigned cases. Constants have overflow bits cleared and are rejected if they no longer fit the destination type.
- `chrec_convert_aggressive` is a more speculative recursive converter used when normal conversion would miss profitable folding opportunities; it sets a caller-provided flag if the rewritten result may overflow.

## Dependencies
- Depends heavily on loop analysis and scalar-evolution infrastructure: `cfgloop.h`, `tree-ssa-loop.h`, `tree-ssa-loop-ivopts.h`, `tree-ssa-loop-niter.h`, `tree-scalar-evolution.h`.
- Uses core folding and type logic from `fold-const.h`, `tree.h`, and GIMPLE context via `gimple.h`/`gimple-expr.h`.
- Runtime decisions rely on loop nesting (`flow_loop_nested_p`, `get_loop`, `get_chrec_loop`), overflow predicates (`nowrap_type_p`, `scev_probably_wraps_p`, `nonwrapping_chrec_p`), and dump infrastructure (`dump_file`, `TDF_SCEV`).

## Integration points
- Serves as the implementation behind the API in `tree-chrec.h`.
- Feeds scalar-evolution consumers in loop trip-count analysis, IV optimization, and loop transforms that need symbolic recurrence arithmetic or type conversion.
- `cleanup_tree_cfg_noloop` in `tree-cfgcleanup.cc` explicitly avoids compacting blocks while SCEV is initialized, showing this file’s broader cache/indexing impact.

## Risks
- Overflow semantics drive many branches. Seemingly harmless refactors can change whether GCC reasons in signed, unsigned, or folded form and alter loop-trip proofs.
- The code intentionally returns `chrec_dont_know` rather than speculate when loops are unrelated, expressions become too large, or conversions cannot be proven safe. Aggressive simplification here would risk unsound SCEV facts.
- Several helpers depend on loop-closed SSA assumptions. When those do not hold, behavior intentionally degrades; callers that assume stronger results may miscompile.
- Recursive tree walks use visited sets because trees can share structure. Removing those guards would risk exponential behavior or cycles.

## Test/build signals
- Dump support via `TDF_SCEV` is the main diagnostic signal for recurrence evaluation and application.
- Assertions (`gcc_assert`, `gcc_checking_assert`, `gcc_unreachable`) encode critical representation invariants such as type compatibility and same-nest recurrence folding.
- Healthy behavior is indirectly signaled by successful loop-trip estimation, IV conversion, and absence of overflow-related miscompilations in scalar-evolution consumers.
