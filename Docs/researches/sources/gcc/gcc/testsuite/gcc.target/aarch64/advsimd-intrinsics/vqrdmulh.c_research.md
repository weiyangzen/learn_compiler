# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrdmulh.c

## Purpose
Exercises the AArch64 AdvSIMD `vqrdmulh*` intrinsics for signed 16-bit and 32-bit vector lanes. The test focuses on three behaviors: normal rounded doubling multiply-high results, true multiply saturation, and the corner case where rounding reaches the saturating numeric value without setting cumulative saturation.

## Important APIs/data structures
- `VECT_VAR_DECL(expected...)`, `expected_mul`, and `expected_round` hold the golden vectors for normal, saturating, and rounding-only cases.
- `TEST_VQRDMULH*` macros wrap `vqrdmulh_s16`, `vqrdmulh_s32`, `vqrdmulhq_s16`, and `vqrdmulhq_s32`, reset the Neon cumulative saturation flag through `Set_Neon_Cumulative_Sat`, then store results with `vst1*`.
- `DECL_VARIABLE`, `VLOAD`, and `VDUP` provide the local vector storage and input initialization used by the shared Neon reference harness.

## Control flow
1. `exec_vqrdmulh` declares 64-bit and 128-bit signed test vectors and clears shared result buffers with `clean_results()`.
2. It loads baseline operands from the harness `buffer`, initializes a second multiplicand vector with `VDUP`, executes all four intrinsic variants, and checks against `expected`.
3. It reruns the same calls with `0x8000`/`0x80000000` operands to force saturation and checks `expected_mul`.
4. It reruns again with `0x8001`/`0x80000001` multiplicands to verify rounding-to-limit without cumulative saturation, then checks `expected_round`.
5. `main` only calls `exec_vqrdmulh`.

## Dependencies
- `<arm_neon.h>` for the intrinsic declarations.
- `arm-neon-ref.h` and `compute-ref-data.h` for the testsuite buffer model, result storage, saturation helpers, and `CHECK` macros.
- The file is self-contained apart from those harness headers.

## Integration points
- Fits the GCC Neon testsuite pattern where each source file exports an `exec_*` worker and a tiny `main`.
- Uses the harness-level saturation bookkeeping, so it validates both instruction lowering and condition-flag side effects as observed by the test macros.
- Shares common input buffers with sibling AdvSIMD intrinsic tests, which keeps expected-value conventions aligned across the directory.

## Risks
- The test is tightly coupled to exact hexadecimal result encodings; any change in expected rounding semantics or in how the harness formats signed results will fail it.
- Coverage is limited to signed 16-bit and 32-bit forms; it does not probe lane or scalar-immediate overloads.
- The cumulative-saturation check is indirect through the shared harness pattern, so regressions in the helper macros could mask intrinsic issues.

## Test/build signals
- No `dg-*` directives are present, so the file relies on the surrounding AArch64 AdvSIMD testsuite configuration for target selection.
- Successful execution requires compiling Neon intrinsics and matching exact `CHECK` output for all three scenarios.
