# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/pmov_u32.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svpmov_u32_z`, `svpmov_lane_u32_m`, `svpmov_lane_m`, `svpmov_u32`, `svpmov`, `svpmov_lane_u32`, and 1 more. It verifies that the wrapper functions generated through `TEST_UNIFORM_Z`, `TEST_COMPARE_Z` lower to the expected assembly patterns, especially `pmov`, `(`, `mov`, `|`, `)`.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_COMPARE_Z`.
- Intrinsics exercised: `svpmov_u32_z`, `svpmov_lane_u32_m`, `svpmov_lane_m`, `svpmov_u32`, `svpmov`, `svpmov_lane_u32`, `svpmov_lane`.
- Key vector/scalar types: `svuint32_t`.
- Expected instruction vocabulary in the comment regexes: `pmov`, `(`, `mov`, `|`, `)`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 10 named cases: `pmov_to_vector`, `pmov_to_vector_1_tied`, `pmov_to_vector_1_untied`, `pmov_to_vector_2`, `pmov_to_vector_3`, `pmov_from_vector`, `pmov_from_vector_0`, `pmov_from_vector_1`, `pmov_from_vector_2`, `pmov_from_vector_3`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup.
- Target selection is refined in-source with `+sve2p1`, so the wrappers are compiled only when the backend accepts the required extension set.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-do assemble { target aarch64_asm_sve2p1_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_sve2p1_ok } } } */`, `/* { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } } */`, `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } } */`.
- Pragma-gated architectural features: `+sve2p1`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svpmov_u32_z`, `svpmov_lane_u32_m`, `svpmov_lane_m`, `svpmov_u32`, `svpmov`, `svpmov_lane_u32`, `svpmov_lane`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`pmov`, `(`, `mov`, `|`, `)`), so benign backend scheduling or register-allocation changes can break it.
- Some environments are intentionally skipped, so regressions can hide in streaming-compatible builds unless related tests cover that mode elsewhere.

## Test/Build Signals
- Build-mode directives: `/* { dg-do assemble { target aarch64_asm_sve2p1_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_sve2p1_ok } } } */`.
- Skip directives: `/* { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } } */`.
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } } */`.
- Observed test coverage footprint: 10 wrapper case(s) and 7 intrinsic spelling(s) in this file.
