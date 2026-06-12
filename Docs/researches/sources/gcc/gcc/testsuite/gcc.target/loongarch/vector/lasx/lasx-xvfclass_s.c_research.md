# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfclass_s.c

## Purpose
This file tests the LASX single-precision floating-point classification intrinsic `__lasx_xvfclass_s`. It verifies that specific 32-bit lane encodings are mapped to the expected classification mask bits in the resulting integer vector.

## Important APIs/Data Structures
- `__m256` holds eight single-precision input lanes.
- `__m256i` holds packed 32-bit classification outputs, asserted as grouped 64-bit chunks.
- `__lasx_xvfclass_s(__m256)` is the only tested intrinsic.
- `ASSERTEQ_64` compares the packed result vector against expected masks.
- Input vectors are populated by writing raw `int` values into each lane, preserving exact bit patterns instead of relying on parsed float constants.
- The file uses `dg-options "-mlasx -w -fno-strict-aliasing"` and `dg-timeout 500`.

## Control Flow
- `main()` is a short, linear list of five scenarios.
- Each scenario fills all eight single-precision lanes, writes the expected classification results into four 64-bit chunks of `__m256i_result`, invokes `__lasx_xvfclass_s`, and checks the result with `ASSERTEQ_64`.
- There are no loops, branches, or helper functions.
- Successful completion returns `0`.

## Dependencies
- `../simd_correctness_check.h` for `ASSERTEQ_64`.
- `<lasxintrin.h>` for LASX types and `__lasx_xvfclass_s`.
- LoongArch LASX-capable compiler/runtime.
- Alias suppression through `-fno-strict-aliasing`.

## Integration Points
- Runs as part of the GCC LoongArch LASX target tests.
- Complements the double-precision classifier test by exercising the single-precision variant.
- Assertion line numbers should make individual lane-pattern regressions easy to identify in harness output.

## Risks
- The expected bitmasks are not explained inline, so the mapping from classification categories to constants remains implicit.
- The test is concise and focused, but only five scenarios are present, so edge-category coverage may be narrower than the double-precision companion file.
- Raw bitwise fixture setup is exact but hard to interpret quickly.
- Unused locals from the shared template make the file noisier than necessary.

## Test/Build Signals
- Build signal: requires `-mlasx -w -fno-strict-aliasing`.
- Harness signal: `dg-timeout 500`.
- Runtime signal: 5 `ASSERTEQ_64` checks must pass and `main` must return `0`.
- Scope signal: the file is tightly scoped to `__lasx_xvfclass_s`, so failures should directly implicate single-precision classification lowering or semantics.
