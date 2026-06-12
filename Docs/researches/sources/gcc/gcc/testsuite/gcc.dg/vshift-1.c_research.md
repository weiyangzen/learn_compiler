# Research: sources/gcc/gcc/testsuite/gcc.dg/vshift-1.c

## Purpose
This runtime optimization test validates vectorization or scalar lowering of loops that perform per-element left and right shifts with elementwise shift counts over signed and unsigned integer arrays of two widths.

## Important APIs/data structures
- Macros `TYPE1` and `TYPE2` default to `int` and `long long`; derivative tests override them.
- Arrays `a`, `b`, `c`, `d`, `e`, `f` hold inputs; `g`, `h`, `j`, `k` hold outputs.
- Functions `f1` through `f9` implement different shift combinations.
- `main()` seeds data with `rand()`, computes reference expressions inline, and aborts on any mismatch.

## Control flow
- Initialize arrays and per-element shift counts.
- Run groups of shift kernels.
- After each group, loop over all `N = 64` elements and compare computed results against direct C shift expressions.
- Abort on the first mismatch.

## Dependencies
- Depends on `stdlib.h`, `rand()`, and `abort()`.
- The `noinline` attributes help preserve the intended kernel boundaries during optimization.

## Integration points
- Covers optimizer correctness for shift loops that are typical vectorization candidates.
- Mixed signed/unsigned and 32-bit/64-bit style widths expand the surface area significantly.

## Risks
- The test relies on chosen shift counts staying within the bit width, which `main()` enforces.
- Randomized data means exact values vary, but the reference checks are computed in-process.

## Test/build signals
- `dg-do run`.
- `dg-options "-O3"`.
- Runtime pass if all array elements match the direct-shift reference computations across all kernels.
