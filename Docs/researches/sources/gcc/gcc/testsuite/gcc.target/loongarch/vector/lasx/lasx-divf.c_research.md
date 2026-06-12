# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-divf.c

## Purpose
This compile-only test checks that plain vectorizable float division stays as real division when reciprocal approximation is not allowed. It specifically guards against the `-mrecip -mfrecipe` pipeline replacing `/` with `xvfrecipe.s` under `-fno-unsafe-math-optimizations`.

## Important APIs/Data Structures
- Global arrays `a[8]`, `b[8]`, and `c[8]` define an 8-lane float workload that matches a 256-bit LASX vector.
- `foo()` is the single kernel: `c[i] = a[i] / b[i]`.
- `dg-final` checks for `xvfdiv.s` and rejects `xvfrecipe.s`.

## Control Flow
`foo()` is a single counted loop over 8 elements. The expected compiler path is loop vectorization into LASX float division rather than reciprocal approximation.

## Dependencies
- GCC testsuite directives.
- LoongArch LASX code generation enabled by `-mlasx`.
- Reciprocal transformation controls from `-mrecip`, `-mfrecipe`, and `-fno-unsafe-math-optimizations`.

## Integration Points
- Sits at the boundary between vectorizer legality checks and math transformation policy.
- Validates that backend support for `xvfrecipe.s` does not override the frontend/middle-end safety gate.

## Risks
- The test only observes instruction selection, not numerical output.
- It assumes the loop vectorizes; if vectorization changes for unrelated reasons, the assembler expectation can fail for a different root cause.

## Test/Build Signals
- `dg-options` uses `-O2 -mrecip -mlasx -mfrecipe -fno-unsafe-math-optimizations`.
- Positive signal: assembler contains `xvfdiv.s`.
- Negative signal: assembler must not contain `xvfrecipe.s`.
