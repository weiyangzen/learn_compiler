# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/scale_fpm.c

## Purpose
- test_vscale_f16: fscale v0.4h, v0.4h, v1.4h ret The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `float16x4_t test_vscale_f16(float16x4_t a, int16x4_t b), float16x8_t test_vscaleq_f16(float16x8_t a, int16x8_t b), float32x2_t test_vscale_f32(float32x2_t a, int32x2_t b), float32x4_t test_vscaleq_f32(float32x4_t a, int32x4_t b), float64x2_t test_vscaleq_f64(float64x2_t a, int64x2_t b)`.
- Key intrinsics/builtins under test include `vscale_f16`, `vscaleq_f16`, `vscale_f32`, `vscaleq_f32`, `vscaleq_f64`.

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

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O3 -march=armv9-a+fp8`.
- Post-build validation uses `check-function-bodies "**" ""`.
