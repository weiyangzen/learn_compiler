# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/xorsign_1.c

Observed source facts: functions/macros include `xorsign_half, xorsign_float, xorsign_double` and `no macros`. Target/build context: dg-do compile ; dg-options "-O2 -ftree-vectorize -ffast-math -fdump-tree-vect-details --save-temps" .

## Purpose
This test pair checks that multiplying a value by the sign of another value is vectorized as a sign-bit xor pattern on AArch64 SVE and still produces correct results for half, single, and double precision.

## Important APIs/Data Structures
The compile file defines `xorsign_half`, `xorsign_float`, and `xorsign_double`, each using `__builtin_copysign*` with a unit-magnitude constant. The run file includes that source directly, prepares fixed-size input/output arrays, and compares every lane against the scalar builtin expression.

## Control Flow
Each kernel runs a linear loop over `n` elements and writes `r[i] = a[i] * copysign(1, b[i])`. The compile test inspects vector dumps and exact assembler idioms such as masked `and` of the sign bit and `eor` to combine signs; the run test simply executes the kernels and aborts on any mismatch.

## Dependencies
The tests rely on GCC builtins for copysign, AArch64 SVE vectorization, and in the run case the hardware-effective target `aarch64_sve_hw`. The runtime file depends directly on `xorsign_1.c` through a textual include.

## Integration Points
This pair links front-end builtin expansion, vectorizer recognition of sign-manipulation idioms, and backend instruction selection for SVE logical operations. The run file is the semantic backstop for the compile-time assembly expectations.

## Risks
Fast-math and floating-point representation details can change how aggressively GCC rewrites the expression. Regressions may preserve vectorization but lose the intended xor-sign idiom, mishandle `_Float16`, or introduce incorrect sign behavior around negative zero-like cases.

## Test/Build Signals
- `dg-do compile `
