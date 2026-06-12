# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrshrn_high_n.c

## Purpose
Tests `vqrshrn_high_n*`, the rounded saturating shift-right narrow intrinsics that preserve an existing low half and write narrowed results into the high half of a wider destination vector. The file covers signed and unsigned narrowing from 16->8, 32->16, and 64->32 bits.

## Important APIs/data structures
- `vector1` supplies the preserved low half, `vector2` supplies the wide lanes to narrow, and `vector_res` receives the combined 128-bit result.
- `TEST_VQRSHRN_HIGH_N*` expands to the six `vqrshrn_high_n_*` overloads and stores with `vst1q_*`.
- `expected`, `expected_sh3`, and `expected_shmax` distinguish nominal behavior from saturation when shifting by `3` or by the full destination bit width.

## Control flow
1. `exec_vqrshrn_high_n` declares the low-half vectors, wide source vectors, and combined result vectors.
2. It loads both low-half and wide inputs from the shared harness buffer, applies arbitrary shift amounts, and checks `expected`.
3. It replaces both inputs with maximal signed or unsigned values, reruns with shift `3`, and checks `expected_sh3`.
4. It repeats once more with maximum legal shift counts (`8`, `16`, `32`) and checks `expected_shmax`.
5. `main` calls `exec_vqrshrn_high_n`.

## Dependencies
- `<arm_neon.h>` for the narrowing intrinsics.
- `arm-neon-ref.h` and `compute-ref-data.h` for declarations, loads, result plumbing, and `CHECK`.
- A local `dg-skip-if` directive excludes Arm 32-bit targets.

## Integration points
- Covers the “high” combining form that GCC must map differently from plain `vqrshrn_n`, because the preserved low half becomes an explicit operand.
- Shares the directory’s standard expected-vector and `exec_*` pattern, making regressions comparable with `vqshrn_high_n.c` and `vqrshrun_high_n.c`.

## Risks
- Since the low half is preserved from `vector1`, an error in operand ordering could still produce half-correct outputs and require careful review.
- The file tests only a few shift constants; it relies on those being representative of both ordinary rounding and saturation edges.
- It assumes the exact lane packing order used by AArch64 little-endian Neon stores.

## Test/build signals
- `/* { dg-skip-if "" { arm*-*-* } } */` signals AArch64-only coverage.
- Runtime success requires all combined vectors to match the expected low-half preservation and high-half narrowing behavior.
