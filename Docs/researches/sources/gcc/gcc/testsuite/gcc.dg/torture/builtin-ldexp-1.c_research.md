# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-ldexp-1.c

## Purpose
Verifies constant folding of `ldexp`, `scalbn`, and `scalbln`, covering zero/sign preservation, identity cases, infinities/NaNs, exact constant scaling, and equivalence with multiplication by powers of two.

## Important APIs/Data Structures
`CKSGN_*` compares signed-zero behavior. `TESTIT` checks exact scalar results, `TESTIT2` covers identity cases where the expected result is a variable, `TESTIT3` validates special values through classification helpers, and `TESTIT4` compares scaling builtins against `exp2` on min/max format constants.

## Control Flow
`foo` executes the macro suite across float, double, and long double, first for `ldexp` and then, when `__FLT_RADIX__ == 2`, for `scalbn` and `scalbln`. `main` invokes `foo(0, 0, 0, 0, 0)`, making this an executable test with direct `link_error` failures if any check is violated.

## Dependencies
The file depends on builtin scaling functions, `__builtin_exp2*`, `__builtin_isinf*`, `__builtin_isnan*`, `__builtin_copysign*`, and target infinity support. DejaGnu also adds target-specific FP options on some platforms.

## Integration Points
This test covers constant folding and special-value semantics for scale-by-power-of-two builtins. It exercises both front-end builtin knowledge and backend/runtime behavior of the lowered operations.

## Risks
Many checks assume radix-two semantics, which is why a large section is guarded by `__FLT_RADIX__ == 2`. Signed zero and extreme exponent handling are the most fragile areas.

## Test/Build Signals
Although marked `dg-do link`, the source contains executable checks through `link_error` calls in `foo`, so it serves as a semantic runtime-style oracle within the link-test pattern. The `-O0` skip indicates reliance on optimization-time folding.
