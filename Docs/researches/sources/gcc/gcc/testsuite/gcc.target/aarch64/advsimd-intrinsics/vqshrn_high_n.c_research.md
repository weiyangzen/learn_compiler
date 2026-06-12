# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqshrn_high_n.c

## Purpose
Tests `vqshrn_high_n*`, the non-rounding saturating shift-right narrow intrinsics that preserve a low half and place the narrowed result in the high half of a destination vector. It covers signed and unsigned 16->8, 32->16, and 64->32 conversions.

## Important APIs/data structures
- `vector1` holds the preserved low half, `vector2` the wide input, and `vector_res` the combined result.
- `TEST_VQSHRN_HIGH_N*` wraps the six intrinsic overloads.
- `expected`, `expected_max_sh3`, and `expected_max_shmax` separate nominal behavior from saturating shifts.

## Control flow
1. `exec_vqshrn_high_n` loads low-half and wide inputs from the harness buffer and checks ordinary shift-right narrowing against `expected`.
2. It replaces all operands with maximum values, reruns with shift `3`, and checks `expected_max_sh3`.
3. It reruns with the maximum legal shift amount for each narrowing width and checks `expected_max_shmax`.
4. `main` calls `exec_vqshrn_high_n`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.
- The file carries `dg-skip-if` to exclude Arm 32-bit targets.

## Integration points
- Pairs with `vqshrn_n.c` as the high-half-preserving form of the same narrowing family.
- Provides a non-rounded reference beside the rounded file `vqrshrn_high_n.c`, which helps isolate regressions to rounding logic vs. narrowing/combining logic.

## Risks
- Operand ordering matters: if GCC swaps the preserved low half and wide input, part of the output can still look plausible.
- The test checks a few sentinel shift amounts rather than the entire valid range.
- Exact hexadecimal expectations assume stable lane packing and store order.

## Test/build signals
- `/* { dg-skip-if "" { arm*-*-* } } */` marks it as AArch64-only.
- Success requires exact combined-vector matches for nominal, shift-by-3, and maximum-shift cases.
