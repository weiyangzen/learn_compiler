# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/lut.c

## Purpose
- test_vluti2_laneu8: luti2 v[0-9]+\.16b, {v[0-9]+\.16b}, v[0-9]+\[0\] luti2 v[0-9]+\.16b, {v[0-9]+\.16b}, v[0-9]+\[1\] ... ret The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `void test_vluti2_laneu8(uint8x8_t a, uint8x8_t b, uint8x16_t results[]), void test_vluti2_lanequ8(uint8x8_t a, uint8x16_t b, uint8x16_t results[]), void test_vluti2q_laneu8(uint8x16_t a, uint8x8_t b, uint8x16_t results[]), void test_vluti2q_lanequ8(uint8x16_t a, uint8x16_t b, uint8x16_t results[]), void test_vluti2_lanes8(int8x8_t a, uint8x8_t b, int8x16_t results[]), void test_vluti2_laneqs8(int8x8_t a, uint8x16_t b, int8x16_t results[]), plus 46 more generated entry points`.
- Key intrinsics/builtins under test include `vluti2_lane_u8`, `vluti2_laneq_u8`, `vluti2q_lane_u8`, `vluti2q_laneq_u8`, `vluti2_lane_s8`, `vluti2_laneq_s8`, `vluti2q_lane_s8`, `vluti2q_laneq_s8`, `vluti2_lane_p8`, `vluti2_laneq_p8`, plus 42 additional calls.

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
- Build flags encoded in the test are `-O3 -march=armv9-a+lut`.
- Post-build validation uses `check-function-bodies "**" ""`.
