# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mlalt_s32.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmlalt_s32`, `svmlalt`, `svmlalt_n_s32`. It verifies that the wrapper functions generated through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_ZX` lower to the expected assembly patterns, especially `smlalt`, `mov`, `movprfx`, `mlalt_w0_s32_untied::`, `mlalt_11_s32_untied::`.

## Important APIs/Data Structures
- Harness macros used: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_ZX`.
- Intrinsics exercised: `svmlalt_s32`, `svmlalt`, `svmlalt_n_s32`.
- Key vector/scalar types: `svint32_t`, `svint16_t`, `int16_t`.
- Expected instruction vocabulary in the comment regexes: `smlalt`, `mov`, `movprfx`, `mlalt_w0_s32_untied::`, `mlalt_11_s32_untied::`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 6 named cases: `mlalt_s32_tied1`, `mlalt_s32_tied2`, `mlalt_s32_tied3`, `mlalt_s32_untied`, `mlalt_w0_s32_tied1`, `mlalt_11_s32_tied1`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; scalar register operand forms; immediate scalar operand forms.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmlalt_s32`, `svmlalt`, `svmlalt_n_s32`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`smlalt`, `mov`, `movprfx`, `mlalt_w0_s32_untied::`, `mlalt_11_s32_untied::`), so benign backend scheduling or register-allocation changes can break it.

## Test/Build Signals
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 6 wrapper case(s) and 3 intrinsic spelling(s) in this file.
