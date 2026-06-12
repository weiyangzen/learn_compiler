# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfmaxa_s.c

## Purpose
This file is the single-precision regression test for absolute-value-based floating selection. It validates `__lasx_xvfmaxa_s` and `__lasx_xvfmina_s` across a wide set of packed float lane patterns.

## Important APIs/data structures
- `__lasx_xvfmaxa_s(__m256, __m256)`: lane-wise absolute-value maximum selection.
- `__lasx_xvfmina_s(__m256, __m256)`: lane-wise absolute-value minimum selection.
- `__m256`: packed float input/output container.
- `ASSERTEQ_32`: exact 32-bit lane comparison.

## Control flow
The file is divided into an `xvfmaxa_s` section followed by an `xvfmina_s` section. The test patterns are more varied than in the double-width version: zeros, small finite values, negative values, infinity encodings, mixed-lane payloads, and repeated patterns that make it obvious when one lane is selected incorrectly. Each case directly encodes both operands and the expected result, calls the intrinsic, and asserts equality before moving on.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options `-mlasx -w -fno-strict-aliasing`

## Integration points
This file complements ordinary single-precision max/min testing by focusing on magnitude-based selection. It is particularly useful for catching accidental backend reuse of `xvfmax_s`/`xvfmin_s` semantics when the absolute variants should ignore sign during comparison.

## Risks
- The file is long and visually repetitive, which makes accidental copy/paste mistakes harder to spot in maintenance edits.
- Raw-bit initialization obscures the intended semantic category of some cases unless the reviewer decodes the float encodings.
- Since exact output bits are asserted, even small policy changes for signed zero or NaN handling could trigger broad failures.

## Test/build signals
- Build signal: requires LASX float absolute-comparison intrinsics to be available.
- Runtime signal: both absolute maximum and absolute minimum paths are covered with many 32-bit lane assertions.
- Regression signal: the larger number of mixed-lane cases makes this file a stronger detector for lane-local selection bugs than a minimal smoke test would be.
