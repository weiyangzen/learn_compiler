# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsll.c

## Purpose
This file is a runtime correctness test for LSX variable left-shift intrinsics. It checks that `__lsx_vsll_b`, `__lsx_vsll_h`, `__lsx_vsll_w`, and `__lsx_vsll_d` shift each lane by counts supplied in another vector operand.

## Important APIs/data structures
- `__m128i`: vector storage for values, shift-count vectors, outputs, and expected results.
- `__lsx_vsll_b`, `__lsx_vsll_h`, `__lsx_vsll_w`, `__lsx_vsll_d`: variable shift-left intrinsics under test.
- The second vector operand is the key data structure because it supplies per-lane shift counts rather than a scalar immediate.
- `ASSERTEQ_64(__LINE__, expected, actual)` checks exact bit results.

## Control flow
`main` is a flat list of 26 cases:
1. Populate the value vector and the shift-count vector.
2. Encode the expected shifted result.
3. Call the corresponding `vsll_*` intrinsic.
4. Assert equality.

The cases are designed to cover zero shifts, nonzero shifts, and mixed lane-width behavior where masking or truncation of shift counts matters.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- DejaGnu options `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Tests the variable-count shift path, which complements the immediate-count path covered by `lsx-vslli.c`.
- Validates backend lane-wise shift semantics, especially how per-lane counts are interpreted.
- Integrates with the standard LoongArch LSX runtime tests.

## Risks
- Shift instructions often mask counts to lane width; if the expected values do not fully stress over-range counts, some bugs may go undetected.
- Manual bit-pattern expectations are error-prone for wide shifts.
- The file depends on aliasing-relaxed compilation for its vector initialization style.

## Test/build signals
- Runtime test compiled with `-mlsx -w -fno-strict-aliasing`.
- Contains 26 `ASSERTEQ_64` checks.
- Covers variable shift-left intrinsics for 8-, 16-, 32-, and 64-bit lanes.
- Passing means every sampled per-lane shift matched the expected bit pattern and `main` returned `0`.
