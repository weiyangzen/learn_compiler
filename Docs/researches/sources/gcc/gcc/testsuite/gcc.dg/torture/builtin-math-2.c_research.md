# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-2.c

## Purpose
Ensures GCC does not incorrectly fold transcendental builtins when their arguments are domain errors, infinities, NaNs, or values whose results overflow/underflow the compile-time numeric libraries.

## Important APIs/Data Structures
Macro families `TESTIT`, `TESTIT2`, `TESTIT2_I1`, `TESTIT2_I2`, `TESTIT2_I2ALL`, `TESTIT_REMQUO`, and `TESTIT_REENT` emit calls that are expected to remain in the tree dump. The covered APIs include `exp2`, inverse trig/hyperbolic functions, `log*`, `tgamma`, `pow`, `sqrt`, `ldexp`/`scalb*`, `logb`/`ilogb`, Bessel `y*`, `remquo`, `remainder`, `drem`, `lgamma_r`, and `gamma_r`.

## Control Flow
`bar()` enumerates values that should block constant folding: NaNs, infinities, boundary-domain errors, and huge exponents. The file then uses a long list of `dg-final scan-tree-dump-times` directives to assert that calls to each builtin remain present in the `original` dump the expected number of times.

## Dependencies
The file depends on `-fdump-tree-original`, infinity support, builtin constructors for NaN/Inf, target FP limits, and DejaGnu scan directives.

## Integration Points
This is a dump-based negative regression: it checks that GCC refrains from folding where compile-time evaluation would be unsound or lossy. It complements the positive folding tests in the neighboring `builtin-math-*` files.

## Risks
The oracle is tightly coupled to dump spelling and exact call counts, so benign internal refactoring can require test updates. It also reflects assumptions about MPFR and GCC internal range limits that may shift over time.

## Test/Build Signals
`dg-do compile` means no runtime execution is required. Success is determined entirely by the `scan-tree-dump-times` expectations on the `original` dump.
