# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vec_reduc_half.c

## Purpose
This file checks reduction code generation for a four-term double-precision dot-product-like expression. The specific concern is how many lane permutation operations are needed when reducing half of a 256-bit vector.

## Important APIs/Data Structures
- Function `foo_1(double *a, double *b)` computes `a[0]*b[0] + ... + a[3]*b[3]`.
- The only explicit signal is a `scan-assembler-times "xvpermi.d" 1`.

## Control Flow
- `foo_1` is a straight-line expression rather than a loop.
- GCC is expected to vectorize or at least lower the expression using LASX operations, with exactly one lane permutation at some point in the reduction.

## Dependencies
- `-O2 -ffast-math -mlasx`.
- No extra headers.

## Integration Points
- Tests reduction lowering quality for fixed-size expressions, not just loop vectorization.
- Depends on `-ffast-math` to make reassociation/vector reduction legal.

## Risks
- Exact permutation count is sensitive to optimizer strategy changes.
- The test checks a narrow shape: one four-element multiply-add reduction only.

## Test/Build Signals
- `scan-assembler-times "xvpermi.d" 1`.
- Compile-only test.
