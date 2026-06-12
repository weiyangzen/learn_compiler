# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vmul_lane_const_lane_1.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vmuld_lane_f64, vmuld_laneq_f64, vmuls_lane_f32, vmuls_laneq_f32. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `float64_t wrap_vmuld_lane_f64(float64_t a, float64x1_t b), float64_t wrap_vmuld_laneq_f64(float64_t a, float64x2_t b), float32_t wrap_vmuls_lane_f32(float32_t a, float32x2_t b), float32_t wrap_vmuls_laneq_f32(float32_t a, float32x4_t b)`.
- Key intrinsics/builtins under test include `vmuld_lane_f64`, `vmuld_laneq_f64`, `vmuls_lane_f32`, `vmuls_laneq_f32`.

## Control Flow
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.

## Risks
- Lane-oriented tests depend on compile-time constant propagation; unexpected folding changes can move failures between parser, semantic, and backend stages.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O0`.
