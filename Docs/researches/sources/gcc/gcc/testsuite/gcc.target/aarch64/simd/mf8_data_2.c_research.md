# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/mf8_data_2.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vcopy_lane_mf8, vcopy_laneq_mf8, vcopyq_lane_mf8, vcopyq_laneq_mf8. The file is executed as a `assemble` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `void test(mfloat8x8_t x8, mfloat8x16_t x16, mfloat8x8x2_t x8x2, mfloat8x16x2_t x16x2, mfloat8x8x3_t x8x3, mfloat8x16x3_t x16x3, mfloat8x8x4_t x8x4, mfloat8x16x4_t x16x4, mfloat8_t *ptr, mfloat8_t scalar)`.
- Key intrinsics/builtins under test include `vcopy_lane_mf8`, `vcopy_laneq_mf8`, `vcopyq_lane_mf8`, `vcopyq_laneq_mf8`, `vdup_lane_mf8`, `vdup_laneq_mf8`, `vdupq_lane_mf8`, `vdupq_laneq_mf8`, `vdupb_lane_mf8`, `vdupb_laneq_mf8`, plus 20 additional calls.

## Control Flow
- Negative coverage is encoded by intentionally invalid intrinsic calls whose diagnostics are matched with inline `dg-error` directives.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- For negative tests, the integration point is the front-end diagnostic path: the test only passes if constant-range validation rejects the bad intrinsic arguments.

## Risks
- Diagnostic wording and range formatting are brittle: front-end message refactors can fail the test even when semantic validation is still correct.
- Lane-oriented tests depend on compile-time constant propagation; unexpected folding changes can move failures between parser, semantic, and backend stages.

## Test/Build Signals
- `dg-do assemble` is the primary mode signal.
- Build flags encoded in the test are `-O -std=gnu23 --save-temps`.
- The file embeds 70 expected compile-time diagnostic check(s).
