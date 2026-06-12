# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/vstn_lane_bf16_1.c

## Purpose
This file is a GCC testsuite case for the ARM NEON/SIMD path. It is an assemble-only probe for vstn lane bf16 variant 1, keeping the source small so backend acceptance and emitted syntax are the primary signals. The file also acts as a thin wrapper around shared test content, retargeting that body with ARM or AVR-specific options and final checks.

## Important APIs/data structures
Included headers or shared test bodies are `"arm_neon.h"`. Locally defined entry points include `test_vst2_lane_bf16`, `test_vst2q_lane_bf16`, `test_vst3_lane_bf16`, `test_vst3q_lane_bf16`, `test_vst4_lane_bf16`, `test_vst4q_lane_bf16`. Important scalar or vector carriers visible in the file include `bfloat16_t`, `bfloat16x4x2_t`, `bfloat16x8x2_t`, `bfloat16x4x3_t`, `bfloat16x8x3_t`, `bfloat16x4x4_t`, `bfloat16x8x4_t`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_v8_2a_bf16_neon_ok`. Build-time tuning is supplied with `arm_v8_2a_bf16_neon`, `"-save-temps -O2 -mfloat-abi=hard"`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It sits at the boundary between ACLE/NEON or MVE intrinsics, vectorizer decisions, and the ARM backend instruction selector. Because the file often wraps shared helper content, its local directives are the integration seam that reuses generic test logic under a different subtarget configuration.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `assemble`. `dg-add-options`: `arm_v8_2a_bf16_neon`. `dg-additional-options`: `"-save-temps -O2 -mfloat-abi=hard"`. `dg-require-effective-target`: `arm_v8_2a_bf16_neon_ok`. `dg-final` checks: 1 directive(s), including `{ check-function-bodies "**" ""`.
