# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vmla_lane_indices_1.c

## Purpose
- Negative test for lane-index validation on AArch64 Advanced SIMD intrinsics. The file is executed as a `compile` testsuite case.
- It narrows code generation to target features requested through `"+fp8fma"`.

## Important APIs/Data Structures
- Top-level test entry points are `void test(float16x4_t f16, float16x8_t f16q, float32x2_t f32, float32x4_t f32q, mfloat8x8_t mf8, mfloat8x16_t mf8q, int x, fpm_t fpm)`.
- Key intrinsics/builtins under test include `vmlalbq_lane_f16_mf8_fpm`, `vmlalbq_laneq_f16_mf8_fpm`, `vmlaltq_lane_f16_mf8_fpm`, `vmlaltq_laneq_f16_mf8_fpm`, `vmlallbbq_lane_f32_mf8_fpm`, `vmlallbbq_laneq_f32_mf8_fpm`, `vmlallbtq_lane_f32_mf8_fpm`, `vmlallbtq_laneq_f32_mf8_fpm`, `vmlalltbq_lane_f32_mf8_fpm`, `vmlalltbq_laneq_f32_mf8_fpm`, plus 2 additional calls.

## Control Flow
- Negative coverage is encoded by intentionally invalid intrinsic calls whose diagnostics are matched with inline `dg-error` directives.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.
- Architecture feature selection is part of the contract through `"+fp8fma"`.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- For negative tests, the integration point is the front-end diagnostic path: the test only passes if constant-range validation rejects the bad intrinsic arguments.

## Risks
- Diagnostic wording and range formatting are brittle: front-end message refactors can fail the test even when semantic validation is still correct.
- Lane-oriented tests depend on compile-time constant propagation; unexpected folding changes can move failures between parser, semantic, and backend stages.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- The file embeds 36 expected compile-time diagnostic check(s).
