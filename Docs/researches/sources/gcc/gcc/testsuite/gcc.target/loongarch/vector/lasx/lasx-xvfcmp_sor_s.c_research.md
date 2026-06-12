# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcmp_sor_s.c

## Purpose
This source checks the LASX ordered compare predicate family via `__lasx_xvfcmp_sor_s` and `__lasx_xvfcmp_sor_d`. It is intended to ensure the compiler produces the correct all-one or all-zero lane masks depending on whether each floating-point lane pair is considered ordered.

## Important APIs and Data Structures
- `__lasx_xvfcmp_sor_s(__m256, __m256)` for eight-lane float ordered comparisons.
- `__lasx_xvfcmp_sor_d(__m256d, __m256d)` for four-lane double ordered comparisons.
- `ASSERTEQ_64` for validating 64-bit chunks of the comparison mask.
- Vector storage is manipulated through cast-based lane writes into `__m256`, `__m256d`, and `__m256i`.

## Control Flow
`main` is a linear list of compare cases. The single-precision ordered tests come first, followed by double-precision ordered tests later in the file. Each case builds input vectors, sets `__m256i_result`, invokes the intrinsic, and immediately checks the returned mask. There is no branching aside from whatever assertion behavior exists in the helper macro.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu `dg-options` for LASX enablement and aliasing relaxation

## Integration Points
This file integrates with GCC's LoongArch target-specific regression harness and exercises the ordered predicate mapping in the LASX compare builtin implementation. Since ordered/unordered behavior is a common source of backend bugs around NaN classification, this file acts as a focused semantic probe for that logic.

## Risks
- The source file name points only to `_sor_s`, but the actual test surface also includes `_sor_d`.
- Case setup is repetitive and manual, which makes silent transcription errors in expected masks plausible.
- The test proves semantic output but does not distinguish between direct instruction emission and any alternative lowering sequence GCC might use.

## Test and Build Signals
- Compile signal: requires LASX-capable toolchain handling `-mlasx`.
- Runtime signal: 22 `ASSERTEQ_64` checks validate both `_sor_s` and `_sor_d`.
- Final signal: `return 0` indicates the ordered-compare masks matched for every encoded scenario.
