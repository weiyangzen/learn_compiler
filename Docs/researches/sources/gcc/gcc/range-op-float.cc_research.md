# Research: sources/gcc/gcc/range-op-float.cc

## Purpose
This file implements floating-point range semantics for GCC's range operator framework. It supplies default `frange` behavior, ordered and unordered floating comparisons, arithmetic transfer functions, reverse range inference for operands, float/integer casts, and registration of float-specific operators in the range-op table.

## Important APIs/Data Structures
- `range_operator::fold_range`, `op1_range`, `op2_range`, `lhs_op1_relation`, `lhs_op2_relation`, `op1_op2_relation`: floating-point specializations and default fallbacks.
- Helpers such as `maybe_isnan`, `frelop_early_resolve`, `frange_nextafter`, `frange_arithmetic`, `float_widen_lhs_range`, and `float_binary_op_range_finish`.
- Comparison operator implementations: `operator_equal`, `operator_not_equal`, `operator_lt`, `operator_le`, `operator_gt`, `operator_ge`, plus unordered forms (`foperator_unordered*`, `foperator_ordered`, `foperator_ltgt`).
- Arithmetic implementations: `operator_plus`, `operator_minus`, `operator_mult`, `foperator_div`, `operator_negate`, `operator_abs`.
- Cast logic in `operator_cast` for float-to-float, float-to-int, and int-to-float transformations.
- `range_op_table::initialize_float_ops()`: binds special tree codes like `UNLE_EXPR`, `UNORDERED_EXPR`, `LTGT_EXPR`, and `RDIV_EXPR` to their float-aware handlers.

## Control Flow
The file starts by defining default float behavior on the base `range_operator`, including NaN-aware forward folding and conservative `false` returns for unsupported mixed overloads. Comparison helpers then use `relation_trio` and `frelop_early_resolve` to short-circuit known true/false outcomes before doing NaN-sensitive interval reasoning.

For arithmetic, forward folding computes lower and upper bounds with `frange_arithmetic`, which rounds toward directed infinities and compensates for excess precision and composite floating modes. Reverse inference (`op1_range` and `op2_range`) typically widens the LHS by roughly one ulp before applying the inverse operator, then normalizes the result with `float_binary_op_range_finish` so reverse reasoning stays conservative in the presence of NaNs, infinities, and division edge cases.

## Dependencies
- Depends on GCC floating-range infrastructure: `frange`, `irange`, `relation_kind`, `relation_trio`, `range_operator`, and `range_op_handler`.
- Uses GCC real-number primitives (`REAL_VALUE_TYPE`, `real_arithmetic`, `real_convert`, `real_nextafter`, `real_trunc`, `real_floor`, `real_ceil`) and target mode predicates like `MODE_COMPOSITE_P`.
- Includes `range-op-mixed.h` for shared helpers such as `empty_range_varying` and boolean-range interpretation.

## Integration Points
- Works with the broader range-op framework through virtual overrides on `range_operator`.
- Registers float-special operators into `range_op_table`, so consumers elsewhere can request handlers by `tree_code` without knowing the concrete classes.
- Reuses generic operators via `range_op_handler`, especially for inverse reasoning such as reducing `x + y = lhs` to a `MINUS_EXPR` fold.

## Risks
- NaN, infinity, signed-zero, and excess-precision semantics are subtle; small mistakes here can produce unsound optimizations rather than obvious failures.
- Reverse range inference deliberately widens bounds to remain conservative, so precision regressions are easy to introduce if helper logic changes.
- Behavior depends on target floating mode features and flags like `flag_rounding_math`, `flag_trapping_math`, and finite-math assumptions, increasing cross-target complexity.

## Test/Build Signals
- `range_op_table::initialize_float_ops()` is a strong build-time integration point: these operators must compile and register cleanly for range analysis to support floating tree codes.
- Local `CHECKING_P` selftests (`range_op_float_tests`) cover representative behavior for negate and NaN-producing addition cases.
- The file's heavy use of GCC floating primitives means successful compilation is also a signal that mode/real APIs still match the operator expectations.
