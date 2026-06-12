# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-complex-1.c

## Purpose
Verifies `__builtin_complex` semantics for float, double, and long double, with specific attention to signed zero, NaN, and infinity preservation in both runtime expressions and static initializers.

## Important APIs/Data Structures
`COMPARE_BODY` checks sign via `copysign`, NaN classification via `__builtin_isnan`, and value equality. The `compare*` helpers apply that logic to scalar and complex types. `VERIFY` builds both a runtime complex value and a static-initializer complex value from the same pair of operands, and `ALL_CHECKS` enumerates all combinations of positive zero, negative zero, NaN, and infinity.

## Control Flow
`main` calls `check_float`, `check_double`, and `check_long_double`. Each type-specific function expands `ALL_CHECKS`, so every interesting operand pair is checked twice: once through a local runtime expression and once through a static complex initializer.

## Dependencies
The file depends on IEEE-like infinity behavior, `__builtin_complex`, `__builtin_copysign*`, `__builtin_isnan`, and the standard GCC builtin constants for NaN and infinity. The harness requires `inf` support and skips AVR because of incomplete double support.

## Integration Points
This sits at the front-end/constant-folder boundary for complex-number construction. It makes sure GCC preserves the scalar bit-level properties of both components when forming complex constants.

## Risks
Signed zero and NaN handling are the critical areas. A regression could preserve numeric equality while still dropping the sign bit, which is why the helper checks sign separately from ordinary comparison.

## Test/Build Signals
`dg-do run` requires the executable to complete without `abort`. The static-initializer checks also give direct coverage of compile-time constant construction, not just runtime evaluation.
