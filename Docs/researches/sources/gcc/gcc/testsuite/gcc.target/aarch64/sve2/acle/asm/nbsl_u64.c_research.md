# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/nbsl_u64.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svnbsl_u64`, `svnbsl`, `svnbsl_n_u64`. It verifies that the wrapper functions generated through `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX` lower to the expected assembly patterns, especially `nbsl`, `mov`, `movprfx`.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- Intrinsics exercised: `svnbsl_u64`, `svnbsl`, `svnbsl_n_u64`.
- Key vector/scalar types: `svuint64_t`, `uint64_t`.
- Expected instruction vocabulary in the comment regexes: `nbsl`, `mov`, `movprfx`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 10 named cases: `nbsl_u64_tied1`, `nbsl_u64_tied2`, `nbsl_u64_tied3`, `nbsl_u64_untied`, `nbsl_x0_u64_tied1`, `nbsl_x0_u64_tied2`, `nbsl_x0_u64_untied`, `nbsl_11_u64_tied1`, `nbsl_11_u64_tied2`, `nbsl_11_u64_untied`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; scalar register operand forms; immediate scalar operand forms.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svnbsl_u64`, `svnbsl`, `svnbsl_n_u64`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`nbsl`, `mov`, `movprfx`), so benign backend scheduling or register-allocation changes can break it.

## Test/Build Signals
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 10 wrapper case(s) and 3 intrinsic spelling(s) in this file.
