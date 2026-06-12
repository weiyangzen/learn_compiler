# Research: sources/gcc/gcc/tree-chrec.h

## Purpose
`tree-chrec.h` defines the public interface and small inline utilities for GCC chain-of-recurrence (`POLYNOMIAL_CHREC`) handling. These objects model scalar evolution across loops and are consumed by scalar-evolution, induction-variable, and loop-optimization code.

## Important APIs/data structures
- Sentinel concepts: `chrec_not_analyzed_yet`, `chrec_dont_know`, and `chrec_known` are treated as unique nodes; `automatically_generated_chrec_p` recognizes the non-`NULL_TREE` sentinels.
- Identity/predicates: `tree_is_chrec`, `chrec_zerop`, `tree_does_not_contain_chrecs`, `chrec_type`.
- Direction enum: `enum ev_direction { EV_DIR_GROWS, EV_DIR_DECREASES, EV_DIR_UNKNOWN }` plus `scev_direction`.
- Folding and conversion: `chrec_fold_plus`, `chrec_fold_minus`, `chrec_fold_multiply`, `chrec_convert`, `chrec_convert_rhs`, `chrec_convert_aggressive`, `chrec_fold_op`.
- Construction and application: `build_polynomial_chrec`, `chrec_apply`, `chrec_apply_map`, `chrec_replace_initial_condition`, `initial_condition`, `initial_condition_in_loop_num`, `evolution_part_in_loop_num`, `hide_evolution_in_other_loops_than_loop`, `reset_evolution_in_loop`, `chrec_merge`.
- Analysis/observers: `eq_evolutions_p`, `is_multivariate_chrec`, `chrec_contains_symbols`, `chrec_contains_symbols_defined_in_loop`, `chrec_contains_undetermined`, `tree_contains_chrecs`, `evolution_function_is_affine_multivariate_p`, `evolution_function_is_univariate_p`, `nb_vars_in_chrec`, `evolution_function_is_invariant_p`, `scev_is_linear_expression`, `evolution_function_right_is_integer_cst`.
- Helper invariants: `no_evolution_in_loop_p`, `evolution_function_is_constant_p`, `evolution_function_is_affine_in_loop`, `evolution_function_is_affine_p`.

## Control flow
The header contains several important inline decision points:
- `tree_is_chrec` classifies either a `POLYNOMIAL_CHREC` or one of the generated sentinel nodes as a chrec.
- `no_evolution_in_loop_p` strips no-ops, hides evolutions from other loops, and reports whether the resulting expression is loop-invariant for a specific loop.
- `build_polynomial_chrec` enforces type compatibility, rejects unknown inputs or non-invariant bases, elides zero steps, then constructs a `POLYNOMIAL_CHREC` with `CHREC_VARIABLE` set to the loop number.
- `evolution_function_is_affine_p` recursively defines the "affine recurrence" predicate used throughout scalar evolution.
- `chrec_fold_op` dispatches binary folding by tree code and intentionally crashes on unsupported operators via `gcc_unreachable`.

## Dependencies
- Depends on GCC tree node macros such as `TREE_CODE`, `TREE_TYPE`, `CHREC_LEFT`, `CHREC_RIGHT`, `CHREC_VARIABLE`.
- Uses loop-aware predicates provided elsewhere, notably `chrec_contains_symbols_defined_in_loop`, `hide_evolution_in_other_loops_than_loop`, `types_compatible_p`, and pointer-offset type predicates.
- Public APIs reference `gimple` and `loop` because conversions and affine checks depend on statement context and loop nesting.

## Integration points
- This header is the primary contract for `tree-chrec.cc`.
- Consumed by scalar evolution, loop trip-count analysis, IV optimizers, and CFG cleanup code that needs SCEV awareness.
- The `build_polynomial_chrec` and affine predicates are foundational for later transforms such as recurrence folding and induction conversion.

## Risks
- The sentinel nodes are pointer-identity objects, not value-equality objects; treating them like normal trees is a common correctness trap.
- Affine and invariance predicates are semantic contracts. If callers bypass them and construct malformed recurrences, later folding/conversion logic can return `chrec_dont_know` or mis-handle overflow assumptions.
- Pointer recurrences are special: the base keeps pointer type while the step uses offset type, so type changes here would destabilize consumers.

## Test/build signals
- Build signal is straightforward: this header must stay consistent with `tree-chrec.cc` and tree macros.
- Runtime validation is indirect: successful scalar-evolution reasoning depends on predicates like `evolution_function_is_affine_p`, `tree_contains_chrecs`, and `eq_evolutions_p` behaving consistently.
