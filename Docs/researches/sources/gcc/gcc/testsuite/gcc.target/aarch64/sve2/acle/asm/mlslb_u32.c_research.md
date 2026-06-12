# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mlslb_u32.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svmlslb_u32`, `svmlslb`, `svmlslb_n_u32`. It verifies that the wrapper functions generated through `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_ZX` lower to the expected assembly patterns, especially `umlslb`, `mov`, `movprfx`, `mlslb_w0_u32_untied::`, `mlslb_11_u32_untied::`.

## Important APIs/Data Structures
- Harness macros used: `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, `TEST_DUAL_ZX`.
- Intrinsics exercised: `svmlslb_u32`, `svmlslb`, `svmlslb_n_u32`.
- Key vector/scalar types: `svuint32_t`, `svuint16_t`, `uint16_t`.
- Expected instruction vocabulary in the comment regexes: `umlslb`, `mov`, `movprfx`, `mlslb_w0_u32_untied::`, `mlslb_11_u32_untied::`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 6 named cases: `mlslb_u32_tied1`, `mlslb_u32_tied2`, `mlslb_u32_tied3`, `mlslb_u32_untied`, `mlslb_w0_u32_tied1`, `mlslb_11_u32_tied1`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; scalar register operand forms; immediate scalar operand forms.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svmlslb_u32`, `svmlslb`, `svmlslb_n_u32`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`umlslb`, `mov`, `movprfx`, `mlslb_w0_u32_untied::`, `mlslb_11_u32_untied::`), so benign backend scheduling or register-allocation changes can break it.

## Test/Build Signals
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 6 wrapper case(s) and 3 intrinsic spelling(s) in this file.
