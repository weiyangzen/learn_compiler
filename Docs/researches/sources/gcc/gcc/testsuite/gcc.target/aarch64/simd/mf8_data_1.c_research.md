# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/mf8_data_1.c

## Purpose
- test_bsl1: bsl v0.8b, v1.8b, v2.8b ret The file is executed as a `assemble` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `mfloat8x8_t test_bsl1(uint8x8_t a, mfloat8x8_t b, mfloat8x8_t c), mfloat8x8_t test_bsl2(mfloat8x8_t a, uint8x8_t b, mfloat8x8_t c), mfloat8x8_t test_bsl3(mfloat8x8_t a, uint8x8_t b, mfloat8x8_t c), mfloat8x16_t test_bslq1(uint8x16_t a, mfloat8x16_t b, mfloat8x16_t c), mfloat8x16_t test_bslq2(mfloat8x16_t a, uint8x16_t b, mfloat8x16_t c), mfloat8x16_t test_bslq3(mfloat8x16_t a, uint8x16_t b, mfloat8x16_t c), plus 171 more generated entry points`.
- Key intrinsics/builtins under test include `vbsl_mf8`, `vbslq_mf8`, `vcombine_mf8`, `vcopy_lane_mf8`, `vcopy_laneq_mf8`, `vcopyq_lane_mf8`, `vcopyq_laneq_mf8`, `vcreate_mf8`, `vdup_n_mf8`, `vdupq_n_mf8`, plus 113 additional calls.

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
- `dg-do assemble` is the primary mode signal.
- Build flags encoded in the test are `-O -std=gnu23 --save-temps`.
- Post-build validation uses `check-function-bodies "**" "" ""`.
