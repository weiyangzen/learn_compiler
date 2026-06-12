# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mlalb_f32.c

## Purpose
This file validates widening lower-half multiply-accumulate lowering for `mlalb_f32`. It checks direct vector operands, scalar forms, and constant forms for correct `fmlalb` emission.

## Important APIs/Data Structures
- Harness macros used: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_ZD`.
- ACLE entry points visible in this file include `svfloat32_t`, `svfloat16_t`, `svmlalb_f32`, `svmlalb`, `svmlalb_n_f32`.
- Data types exercised: `svfloat32_t`, `svfloat16_t`, `float16_t`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- The sequence progresses from simple tied cases to untied forms, then to scalar or lane specializations and reserved-register stress cases that force register moves or save/restore patterns.
- Lane or immediate coverage includes `2`.
- Named cases in source order: `mlalb_f32_tied1`, `mlalb_f32_tied2`, `mlalb_f32_tied3`, `mlalb_f32_untied`, `mlalb_h7_f32_tied1`, `mlalb_h7_f32_untied`, `mlalb_2_f32_tied1`, `mlalb_2_f32_untied`.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It exercises register tying, `movprfx` insertion, scalar/lane materialization, and special register handling in the arithmetic combiner.

## Risks
- Register overlap and lane/scalar extraction are the main hazards. These files explicitly exercise tied operands, high-numbered lane registers, and constant/scalar forms to catch rewriting bugs.

## Test/Build Signals
- DejaGnu directives present: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Assembly matching is centered on these mnemonics: `fmlalb` x8, `movprfx` x5, `mov` x4, `fmov` x2.
- Test-case count: 8 macro-expanded functions.
