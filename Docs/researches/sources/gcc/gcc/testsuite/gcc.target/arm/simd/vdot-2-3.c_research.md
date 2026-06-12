# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/vdot-2-3.c

## Purpose
This file is a GCC testsuite case for the ARM NEON/SIMD path. The leading comment frames it as: Unsigned-Signed Dot Product instructions.. It is structured as a negative assemble { target { arm*-*-* test around vdot variant 2 variant 3, ensuring GCC rejects invalid source patterns or intrinsic arguments with the expected diagnostic.

## Important APIs/data structures
Included headers or shared test bodies are `<arm_neon.h>`. Locally defined entry points include `usfoo_lane`, `usfooq_lane`. Important scalar or vector carriers visible in the file include `int32x2_t`, `uint8x8_t`, `int8x8_t`, `int32x4_t`, `uint8x16_t`.

## Control flow
There is little meaningful runtime control flow because the intended outcome is front-end or intrinsic diagnostic rejection during compilation.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_v8_2a_i8mm_ok`. Build-time tuning is supplied with `arm_v8_2a_i8mm`, `"--save-temps"`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It sits at the boundary between ACLE/NEON or MVE intrinsics, vectorizer decisions, and the ARM backend instruction selector.

## Risks
The main risk is silent acceptance drift: a frontend or intrinsic checker regression could start accepting an out-of-range lane, illegal operand shape, or otherwise invalid builtin call, weakening diagnostics without immediately breaking unrelated tests.

## Test/build signals
`dg-do`: `assemble { target { arm*-*-*`. `dg-add-options`: `arm_v8_2a_i8mm`. `dg-additional-options`: `"--save-temps"`. `dg-require-effective-target`: `arm_v8_2a_i8mm_ok`. `dg-error` expectations: `"lane -1 out of range 0 - 1" "" { target *-*-*`; `"lane 2 out of range 0 - 1" "" { target *-*-*`.
