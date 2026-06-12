# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mls_lane_u16.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmls_lane_u16`, `svmls_lane`. It verifies that the wrapper functions generated through `TEST_UNIFORM_Z`, `TEST_DUAL_LANE_REG` lower to the expected assembly patterns, especially `mls`, `mov`, `movprfx`, `str`, `ldr`.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_DUAL_LANE_REG`.
- Intrinsics exercised: `svmls_lane_u16`, `svmls_lane`.
- Key vector/scalar types: `svuint16_t`.
- Expected instruction vocabulary in the comment regexes: `mls`, `mov`, `movprfx`, `str`, `ldr`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 13 named cases: `mls_lane_0_u16_tied1`, `mls_lane_0_u16_tied2`, `mls_lane_0_u16_tied3`, `mls_lane_0_u16_untied`, `mls_lane_1_u16`, `mls_lane_2_u16`, `mls_lane_3_u16`, `mls_lane_4_u16`, `mls_lane_5_u16`, `mls_lane_6_u16`, `mls_lane_7_u16`, `mls_lane_z8_u16`, `mls_lane_z16_u16`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; immediate scalar operand forms; high register lane sources that trigger save/restore or rematerialization.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmls_lane_u16`, `svmls_lane`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`mls`, `mov`, `movprfx`, `str`, `ldr`), so benign backend scheduling or register-allocation changes can break it.
- High-numbered architectural registers appear in the coverage, making the test sensitive to save/restore, rematerialization, and temporary register selection details.

## Test/Build Signals
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 13 wrapper case(s) and 2 intrinsic spelling(s) in this file.
