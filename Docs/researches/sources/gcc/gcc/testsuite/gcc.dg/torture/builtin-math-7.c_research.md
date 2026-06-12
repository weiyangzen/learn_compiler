# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-7.c

## Purpose
Checks compile-time and runtime correctness of complex multiplication and division folding, including overflow avoidance and special infinity-containing cases from C99 Annex G.

## Important APIs/Data Structures
`COMPILETIME_TESTIT`, `STATICINIT_TESTIT`, and `RUNTIME_TESTIT` validate the same expression in different evaluation modes. `TESTIT` combines them, and `TEST_ONE_PART_INF` specifically checks that either the real or imaginary component is infinite for certain special cases.

## Control Flow
`main` first exercises ordinary finite complex multiply/divide cases for `double` and `int`, then an overflow-resistant ratio of huge `double` values, then one accuracy-sensitive compile-time multiply, and finally Annex G-style cases involving infinite imaginary components and division by zero.

## Dependencies
The file depends on infinity support, IEEE options, complex arithmetic support, and both compile-time and runtime evaluation of `_Complex` expressions. `ERROR_FUNC` switches between `link_error` and `__builtin_abort` depending on optimization.

## Integration Points
This test spans constant folding, static initialization, and runtime arithmetic for complex multiply/divide. It verifies that all three layers agree on results and special-value handling.

## Risks
Different evaluation modes can diverge, which is why the file checks all of them. Target defaults such as reciprocal-math can also interfere, documented by the explicit skip for C6X.

## Test/Build Signals
`dg-do run` means the executable must pass both compile-time-derived and runtime checks. The `large_double` and IEEE requirements show that this case depends on reasonably complete floating-point support.
