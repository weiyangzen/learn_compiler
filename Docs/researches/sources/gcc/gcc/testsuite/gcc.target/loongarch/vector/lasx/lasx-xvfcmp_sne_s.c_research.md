# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcmp_sne_s.c

## Purpose
This file tests not-equal semantics for LASX vector floating-point compares. It covers ordered not-equal through `__lasx_xvfcmp_sne_s` and `__lasx_xvfcmp_sne_d`, and it extends to unordered-or-not-equal behavior with `__lasx_xvfcmp_sune_s` and `__lasx_xvfcmp_sune_d`.

## Important APIs and Data Structures
- `__lasx_xvfcmp_sne_s` and `__lasx_xvfcmp_sne_d` generate masks for ordered inequality.
- `__lasx_xvfcmp_sune_s` and `__lasx_xvfcmp_sune_d` generate masks for unordered-or-inequality.
- `ASSERTEQ_64` performs mask equality checks.
- Input and expected vectors are built from raw integer patterns stored into `__m256`, `__m256d`, and `__m256i`.

## Control Flow
The file follows the same explicit case-by-case pattern as the other LASX tests. It begins with `_sne_s` cases, then later adds `_sune_s`, and finishes with the corresponding `_d` variants. Each case is independent and immediately asserted, which localizes failures to a specific literal pattern set even though all logic is in one function.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu compile options requiring LASX and disabling strict-aliasing assumptions

## Integration Points
The test is part of the LoongArch LASX target suite and validates the bridge from GCC intrinsics to backend compare-mask semantics. The inclusion of both ordered and unordered not-equal variants means the file helps verify both standard inequality lowering and NaN-sensitive predicate handling across float and double widths.

## Risks
- The source mixes four related intrinsic families in one place, so a single failing test file can represent multiple backend fault classes.
- Lane values are encoded as hex bit patterns, which is precise for edge cases but opaque for human review.
- Because the compare results are checked only as integer masks, the file does not document expected floating-point reasoning inline, which slows diagnosis.

## Test and Build Signals
- Build signal: must compile with `-mlasx -w -fno-strict-aliasing`.
- Runtime signal: 40 `ASSERTEQ_64` checks cover `_sne_*` and `_sune_*`.
- Success signal: `main` returns `0` after all ordered and unordered inequality masks match the expected vector results.
