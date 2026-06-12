# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqshrn_n.c

## Purpose
Validates `vqshrn_n*`, the non-rounding saturating shift-right narrow intrinsics without a preserved low half. It covers signed and unsigned narrowing from 16/32/64 bits into 8/16/32 bits.

## Important APIs/data structures
- `vector` is the wide source and `vector_res` the narrow result.
- `TEST_VQSHRN_N*` is the central macro for invoking each intrinsic and clearing cumulative saturation before each call.
- The expected result sets are `expected`, `expected_max_sh3`, and `expected_max_shmax`.

## Control flow
1. `exec_vqshrn_n` loads wide inputs from the shared buffer and checks ordinary shift-right narrowing against `expected`.
2. It then duplicates maximum signed and unsigned values into the sources, tests shift `3`, and checks `expected_max_sh3`.
3. It repeats with maximum legal shift counts and checks `expected_max_shmax`.
4. `main` calls `exec_vqshrn_n`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.

## Integration points
- Acts as the plain narrowing counterpart to `vqshrn_high_n.c`.
- Gives GCC a direct test for immediate saturating narrowing separate from the rounded `vqrshrn_n.c` path.

## Risks
- Because the expected tables are manual, updates to the shared input buffer would force synchronized edits here.
- Only immediate right shifts are tested; vector-controlled shift counts are not.
- Saturation behavior is observed through the harness pattern, so helper regressions can complicate diagnosis.

## Test/build signals
- No file-local `dg-*` directives are present.
- Runtime `CHECK` success across all width/sign combinations is the primary signal that the intrinsic lowering is correct.
