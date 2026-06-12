# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mla_lane_u16.c

## Purpose
This file tests lane-based multiply-accumulate lowering for `mla_lane_u16`. It ensures the chosen lane index, tied operands, and special lane-source registers all map to the expected `mla ... [lane]` form.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_DUAL_LANE_REG`.
- ACLE entry points visible in this file include `svuint16_t`, `svmla_lane_u16`, `svmla_lane`.
- Data types exercised: `svuint16_t`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- The sequence progresses from simple tied cases to untied forms, then to scalar or lane specializations and reserved-register stress cases that force register moves or save/restore patterns.
- Lane or immediate coverage includes `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`.
- Named cases in source order: `mla_lane_0_u16_tied1`, `mla_lane_0_u16_tied2`, `mla_lane_0_u16_tied3`, `mla_lane_0_u16_untied`, `mla_lane_1_u16`, `mla_lane_2_u16`, `mla_lane_3_u16`, `mla_lane_4_u16`, `mla_lane_5_u16`, `mla_lane_6_u16`, and 3 more.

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
- Assembly matching is centered on these mnemonics: `mla` x13, `mov` x4, `movprfx` x3, `str` x1.
- Test-case count: 13 macro-expanded functions.
