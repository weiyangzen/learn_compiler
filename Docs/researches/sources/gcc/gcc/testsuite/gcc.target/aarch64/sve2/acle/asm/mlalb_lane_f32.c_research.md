# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mlalb_lane_f32.c

## Purpose
This file validates lane-selecting widening multiply-accumulate lowering for `mlalb_lane_f32`. It focuses on lane-immediate encoding, tied and untied destinations, and special handling for lane-source registers such as `z8` and `z16`.

## Important APIs/Data Structures
- Harness macros used: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_LANE_REG`.
- ACLE entry points visible in this file include `svfloat32_t`, `svfloat16_t`, `svmlalb_lane_f32`, `svmlalb_lane`.
- Data types exercised: `svfloat32_t`, `svfloat16_t`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- The sequence progresses from simple tied cases to untied forms, then to scalar or lane specializations and reserved-register stress cases that force register moves or save/restore patterns.
- Lane or immediate coverage includes `0`, `1`.
- Named cases in source order: `mlalb_lane_0_f32_tied1`, `mlalb_lane_0_f32_tied2`, `mlalb_lane_0_f32_tied3`, `mlalb_lane_0_f32_untied`, `mlalb_lane_1_f32`, `mlalb_lane_z8_f32`, `mlalb_lane_z16_f32`.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It exercises register tying, `movprfx` insertion, scalar/lane materialization, and special register handling in the arithmetic combiner.

## Risks
- Register overlap and lane/scalar extraction are the main hazards. These files explicitly exercise tied operands, high-numbered lane registers, and constant/scalar forms to catch rewriting bugs.
- Lane tests are especially sensitive to reserved or high-numbered registers because some cases require save/restore or register-copy sequences before reusing the lane source.

## Test/Build Signals
- DejaGnu directives present: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Assembly matching is centered on these mnemonics: `fmlalb` x7, `mov` x4, `movprfx` x3, `str` x1.
- Test-case count: 7 macro-expanded functions.
