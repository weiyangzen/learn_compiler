# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vdot4_fpm.c

## Purpose
- test_vdot_f32_fpm: msr fpmr, x0 fdot v0.2s, v1.8b, v2.8b ret The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `float32x2_t test_vdot_f32_fpm(float32x2_t a, mfloat8x8_t b, mfloat8x8_t c, fpm_t d), float32x4_t test_vdotq_f32_fpm(float32x4_t a, mfloat8x16_t b, mfloat8x16_t c, fpm_t d), float32x2_t test_vdot_lane_f32_fpm_0(float32x2_t a, mfloat8x8_t b, mfloat8x8_t c, fpm_t d), float32x2_t test_vdot_lane_f32_fpm_1(float32x2_t a, mfloat8x8_t b, mfloat8x8_t c, fpm_t d), float32x2_t test_vdot_laneq_f32_fpm_0(float32x2_t a, mfloat8x8_t b, mfloat8x16_t c, fpm_t d), float32x2_t test_vdot_laneq_f32_fpm_3(float32x2_t a, mfloat8x8_t b, mfloat8x16_t c, fpm_t d), plus 4 more generated entry points`.
- Key intrinsics/builtins under test include `vdot_f32_mf8_fpm`, `vdotq_f32_mf8_fpm`, `vdot_lane_f32_mf8_fpm`, `vdot_laneq_f32_mf8_fpm`, `vdotq_lane_f32_mf8_fpm`, `vdotq_laneq_f32_mf8_fpm`.

## Control Flow
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- `check-function-bodies` ties the source wrappers to exact or regex-based assembly bodies, so backend pattern selection is part of the observable contract.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.
- Lane-oriented tests depend on compile-time constant propagation; unexpected folding changes can move failures between parser, semantic, and backend stages.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O3 -march=armv9-a+fp8dot4 -moverride=tune=cheap_fpmr_write`.
- Post-build validation uses `check-function-bodies "**" ""`.
