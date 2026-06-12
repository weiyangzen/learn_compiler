# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-recip-divf.c

## Purpose
This test ensures that under aggressive reciprocal math settings, vectorized float division is transformed to use LASX reciprocal estimate instructions. It is the permissive counterpart to `lasx-divf.c`.

## Important APIs/Data Structures
- Arrays `a[8]`, `b[8]`, and `c[8]` provide an 8-float vectorizable workload.
- `foo()` computes `c[i] = a[i] / b[i]`.
- The final assembler check looks for `xvfrecipe.s`.

## Control Flow
`foo()` is a straight 8-iteration loop. With `-ffast-math -mrecip -mfrecipe`, GCC is expected to vectorize the loop and legalize division through reciprocal estimate expansion rather than exact divide.

## Dependencies
- LASX enabled by `-mlasx`.
- Reciprocal estimate feature enabled by `-mfrecipe`.
- Fast-math permission from `-ffast-math`.

## Integration Points
- Covers the interaction between math-optimization flags and the LoongArch vector backend.
- Acts as a policy check that approximate reciprocal generation is turned on only when the command line allows it.

## Risks
- Presence of `xvfrecipe.s` alone does not prove the full optimized sequence is ideal or numerically acceptable.
- If vectorization fails, the same scan can fail for reasons unrelated to reciprocal transformation.

## Test/Build Signals
- Compile-only test with `-O2 -ffast-math -mrecip -mlasx -mfrecipe`.
- Required assembler signal: `xvfrecipe.s`.
