# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmskltz.c

## Purpose
Tests LSX negative-lane mask generation for byte, halfword, word, and doubleword elements. The file checks that `vmskltz_*` intrinsics correctly compress sign information into result masks for zero, fully negative, mixed, and boundary-valued inputs.

## Important APIs/Data Structures
- `__lsx_vmskltz_b`, `__lsx_vmskltz_h`, `__lsx_vmskltz_w`, `__lsx_vmskltz_d`
- `__m128i` vectors for source data and expected bitmasks
- `ASSERTEQ_64` for validation
- Input vectors are written via 64-bit alias stores into `__m128i`

## Control Flow
`main()` advances case by case with no branching. Early cases establish baseline behavior for all-negative and all-zero vectors, then the file mixes element widths throughout to target specific sign-bit layouts. For each scenario it materializes an input vector, prepares the exact expected mask, calls the width-specific intrinsic, and asserts.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration Points
The file is one of the LSX predicate-mask runtime tests in the GCC testsuite. It depends on consistent mask encoding across intrinsics and works alongside `vmskgez` and `vmsknz` tests to cover sign-based and nonzero-based mask operations.

## Risks
- Because the cases interleave widths rather than isolating each width in a dedicated section, future maintainers may miss gaps in per-width coverage.
- Results are hand-encoded masks, so a misunderstanding of mask bit ordering would invalidate the test itself.
- The file stresses many sign-pattern combinations but not every minimum/maximum value for each width.

## Test/Build Signals
- LSX code generation is required.
- Runtime success is implicit; `ASSERTEQ_64` line numbers identify exactly which sign-mask scenario failed.
