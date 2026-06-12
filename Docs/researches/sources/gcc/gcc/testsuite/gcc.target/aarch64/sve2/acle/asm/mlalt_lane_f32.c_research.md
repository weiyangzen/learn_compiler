# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mlalt_lane_f32.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmlalt_lane_f32`, `svmlalt_lane`. It verifies that the wrapper functions generated through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_LANE_REG` lower to the expected assembly patterns, especially `fmlalt`, `mov`, `movprfx`, `str`, `ldr`.

## Important APIs/Data Structures
- Harness macros used: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_LANE_REG`.
- Intrinsics exercised: `svmlalt_lane_f32`, `svmlalt_lane`.
- Key vector/scalar types: `svfloat32_t`, `svfloat16_t`.
- Expected instruction vocabulary in the comment regexes: `fmlalt`, `mov`, `movprfx`, `str`, `ldr`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 7 named cases: `mlalt_lane_0_f32_tied1`, `mlalt_lane_0_f32_tied2`, `mlalt_lane_0_f32_tied3`, `mlalt_lane_0_f32_untied`, `mlalt_lane_1_f32`, `mlalt_lane_z8_f32`, `mlalt_lane_z16_f32`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; high register lane sources that trigger save/restore or rematerialization.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmlalt_lane_f32`, `svmlalt_lane`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`fmlalt`, `mov`, `movprfx`, `str`, `ldr`), so benign backend scheduling or register-allocation changes can break it.
- High-numbered architectural registers appear in the coverage, making the test sensitive to save/restore, rematerialization, and temporary register selection details.

## Test/Build Signals
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 7 wrapper case(s) and 2 intrinsic spelling(s) in this file.
