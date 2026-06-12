# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-49.c

## Purpose
This PR `tree-optimization/113372` regression checks a mixed expression involving modulo, negation, multiplication, and overflow builtins across `_BitInt(6384)`, `_BitInt(4745)`, and small globals. The expected outcome is that the whole path simplifies to zero without spurious overflow flags.

## Important APIs/Data Structures
Globals `a`, `b`, and `c` are `_BitInt(8)`. `foo(_BitInt(6384) y)` computes `_BitInt(4745) x = -(b % y) * b`, uses `__builtin_sub_overflow_p(-y, 0, 0)`, folds that into `__builtin_add_overflow_p(i, 0, a)`, stores into `c`, and returns `x`.

## Control Flow
`main` only runs the test when `__BITINT_MAXWIDTH__ >= 6384`. It calls `foo(4)` and aborts unless both the returned value and side-effected `c` are zero.

## Dependencies
The file depends on large-width `_BitInt` support and GCC overflow builtins. It uses `-std=c23 -pedantic-errors` and explicitly skips several optimization modes unless expensive tests are enabled.

## Integration Points
This test targets middle-end reasoning about mixed-size `_BitInt` arithmetic, especially where overflow predicates are computed from giant widths but feed smaller scalar expressions.

## Risks
The risky behavior is incorrect propagation of overflow flags or wrong zero-folding when `%`, unary minus, and builtins interact across unrelated widths. Either mistake would produce a nonzero return or mutate `c`.

## Test/Build Signals
Success signal: `foo(4)` returns `0` and `c` remains `0`. Build signal: targets without 6384-bit support compile only the empty `main` path.
