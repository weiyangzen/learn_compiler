# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/vdot-2-2.c

## Purpose
This file is a GCC testsuite case for the ARM NEON/SIMD path. The leading comment frames it as: Unsigned-Signed Dot Product instructions.. It is primarily a assemble { target { arm*-*-*-time code-generation test for vdot variant 2 variant 2, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Included headers or shared test bodies are `<arm_neon.h>`. Locally defined entry points include `usfoo`, `usfooq`, `usfoo_lane`, `usfooq_lane`, `sfoo_lane`, `sfooq_lane`, `usfoo_laneq`, `usfooq_laneq`. Important scalar or vector carriers visible in the file include `int32x2_t`, `uint8x8_t`, `int8x8_t`, `int32x4_t`, `uint8x16_t`, `int8x16_t`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_hard_ok`, `arm_v8_2a_i8mm_ok`. Build-time tuning is supplied with `arm_v8_2a_i8mm`, `"-O -save-temps -mfloat-abi=hard -mbig-endian -mfpu=auto"`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It sits at the boundary between ACLE/NEON or MVE intrinsics, vectorizer decisions, and the ARM backend instruction selector.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `assemble { target { arm*-*-*`. `dg-add-options`: `arm_v8_2a_i8mm`. `dg-additional-options`: `"-O -save-temps -mfloat-abi=hard -mbig-endian -mfpu=auto"`. `dg-require-effective-target`: `arm_hard_ok`, `arm_v8_2a_i8mm_ok`. `dg-final` checks: 1 directive(s), including `{ check-function-bodies "**" ""`.
