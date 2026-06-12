# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/lut-incorrect-range.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `lut-incorrect-range.c`. It centers on top-level functions `test_var`, `test_vluti2_laneu8`, `test_vluti2_lanes8`, `test_vluti2_lanep8`, and others; key operations through `vluti2q_lane_u8`, `vluti2q_laneq_u8`, `vluti4q_lane_u8`, `vluti4q_laneq_u8`, `vluti2_lane_u8`, and related calls.

## Important APIs/Data Structures
- Defined entry points: `test_var`, `test_vluti2_laneu8`, `test_vluti2_lanes8`, `test_vluti2_lanep8`, `test_vluti2_laneu16`, `test_vluti2_lanes16`, `test_vluti2_lanep16`, `test_vluti2_lanef16`, `test_vluti2_lanebf16`, `test_vluti4q_laneu8`, and additional helpers
- Referenced external or forward-declared functions: `vluti2q_lane_u8`, `vluti2q_laneq_u8`, `vluti4q_lane_u8`, `vluti4q_laneq_u8`, `vluti2_lane_u8`, `vluti2_laneq_u8`, `vluti2_lane_s8`, `vluti2_laneq_s8`, `vluti2q_lane_s8`, `vluti2q_laneq_s8`, and others
- Important data types: `uint8x16_t`, `uint8x8_t`, `int8x8_t`, `int8x16_t`, `poly8x8_t`, `poly8x16_t`, `uint16x4_t`, `uint16x8_t`, `int16x4_t`, `int16x8_t`, `poly16x4_t`, `poly16x8_t`, and related vector types
- Compiler builtins or ACLE intrinsics under test: `vluti2q_lane_u8`, `vluti2q_laneq_u8`, `vluti4q_lane_u8`, `vluti4q_laneq_u8`, `vluti2_lane_u8`, `vluti2_laneq_u8`, `vluti2_lane_s8`, `vluti2_laneq_s8`, `vluti2q_lane_s8`, `vluti2q_laneq_s8`, `vluti2_lane_p8`, `vluti2_laneq_p8`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-additional-options "-O3 -march=armv9-a+lut" }`
- Referenced call targets or helper APIs: `vluti2q_lane_u8`, `vluti2q_laneq_u8`, `vluti4q_lane_u8`, `vluti4q_laneq_u8`, `vluti2_lane_u8`, `vluti2_laneq_u8`, `vluti2_lane_s8`, `vluti2_laneq_s8`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-additional-options "-O3 -march=armv9-a+lut" }`; `{ dg-error {argument 3 of 'vluti2q_lane_u8' must be an integer constant expression} }`; `{ dg-error {argument 3 of 'vluti2q_laneq_u8' must be an integer constant expression} }`; `{ dg-error {argument 3 of 'vluti4q_lane_u8' must be an integer constant expression} }`; `{ dg-error {argument 3 of 'vluti4q_laneq_u8' must be an integer constant expression} }`; `{ dg-error {passing -1 to argument 3 [^\n] , which expects a value in the range \[0, 1\]} }`; `{ dg-error {passing 2 to argument 3 [^\n] , which expects a value in the range \[0, 1\]} }`; `{ dg-error {passing -1 to argument 3 [^\n] , which expects a value in the range \[0, 3\]} }`; `{ dg-error {passing 4 to argument 3 [^\n] , which expects a value in the range \[0, 3\]} }`; additional directives omitted
