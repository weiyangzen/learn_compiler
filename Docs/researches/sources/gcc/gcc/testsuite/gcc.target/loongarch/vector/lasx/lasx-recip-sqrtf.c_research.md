# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-recip-sqrtf.c

## Purpose
This file checks that several square-root-related float expressions are rewritten to use LASX reciprocal-square-root estimates when fast-math and reciprocal transforms are enabled.

## Important APIs/Data Structures
- Arrays `a[8]`, `b[8]`, and `c[8]`.
- External scalar declaration `sqrtf(float)`.
- Three kernels:
  - `foo1`: `a[i] / sqrtf(b[i])`
  - `foo2`: `sqrtf(a[i] / b[i])`
  - `foo3`: `sqrtf(a[i])`

## Control Flow
Each function is a single 8-iteration loop over float arrays. The optimizer should identify three separate opportunities to use `xvfrsqrte.s`, which is why the scan expects the mnemonic three times overall.

## Dependencies
- `-O2 -ffast-math -mrecip -mlasx -mfrecipe`.
- GCC vectorizer and math simplifier.
- LASX reciprocal-estimate instruction support.

## Integration Points
- Exercises middle-end algebraic rewrites before backend LASX instruction selection.
- Confirms the backend can serve multiple expression shapes, not just direct reciprocal square root.

## Risks
- The test does not verify whether the compiler adds refinement steps around the estimate.
- It is sensitive to optimization strategy changes that preserve semantics but alter instruction counts.

## Test/Build Signals
- Compile-only with a `scan-assembler-times "xvfrsqrte.s" 3` requirement.
- Missing or reduced count suggests either legalization, vectorization, or math-rewrite regressions.
