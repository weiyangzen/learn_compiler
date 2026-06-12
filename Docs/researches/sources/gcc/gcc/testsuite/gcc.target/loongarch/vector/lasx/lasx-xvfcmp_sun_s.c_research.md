# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcmp_sun_s.c

## Purpose
This file validates the unordered compare predicate family for LASX vectors. It directly tests `__lasx_xvfcmp_sun_s` on single-precision inputs and `__lasx_xvfcmp_sun_d` on double-precision inputs, checking that unordered classifications produce the expected comparison masks.

## Important APIs and Data Structures
- `__lasx_xvfcmp_sun_s(__m256, __m256)` for float-lane unordered comparisons.
- `__lasx_xvfcmp_sun_d(__m256d, __m256d)` for double-lane unordered comparisons.
- `ASSERTEQ_64` from the shared SIMD helper header.
- The program uses `__m256`, `__m256d`, and `__m256i` as raw bit-pattern carriers, with scalar integers written into lane storage directly.

## Control Flow
The function is a flat sequence of 17 cases. It starts with single-precision unordered comparisons, then transitions into double-precision unordered comparisons near the end. For each case, inputs and expected masks are written explicitly, the intrinsic is called once, and `ASSERTEQ_64` checks the resulting mask before execution proceeds.

## Dependencies
- `../simd_correctness_check.h` for assertion support.
- `<lasxintrin.h>` for LASX intrinsic declarations.
- The DejaGnu source directive supplies `-mlasx -w -fno-strict-aliasing`.

## Integration Points
Inside the GCC testsuite, this file validates predicate handling for unordered floating-point comparisons, which is especially relevant for NaN-sensitive backend behavior. It integrates the target intrinsic interface, the LoongArch LASX builtin expansion path, and the common SIMD result-checking harness.

## Risks
- The file is compact relative to some others in the group, so its scenario coverage is narrower even though unordered predicates are often corner-case heavy.
- `_d` testing is hidden inside a file named `_sun_s`, which can obscure full coverage during maintenance.
- Hex-encoded lane setup is precise for edge cases but hard to audit without mentally decoding IEEE-754 patterns.

## Test and Build Signals
- Build signal: successful compilation depends on LASX support and the provided `dg-options`.
- Runtime signal: 17 `ASSERTEQ_64` checks cover `_sun_s` and `_sun_d`.
- Pass signal: reaching `return 0` means all unordered compare masks matched their expected values.
