# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cnt_u16.c

## Purpose
This file validates unsigned count lowering for `svcnt_u16_*` and overloaded `svcnt_*` calls on `svuint16_t` vectors. It is more alias-heavy than the signed variants and is designed to prove that GCC keeps the same `cnt` semantics across merge, zeroing, and `x` forms while choosing the correct `.h` lane encoding.

## Important APIs/Data Structures
The relevant data structure is `svuint16_t` for both input and output. The file uses `TEST_UNIFORM_Z` cases to cover destination/source alias permutations such as tied destination-and-source, tied destination-only, tied source-only, and fully untied forms.

## Control Flow
The body is a linear series of test functions. Merge-mode tests cover multiple register-alias cases, then zeroing-mode tests verify `movprfx` with `/z` semantics, and the final pair checks the `x` form. Each function is preceded by a regex that documents the exact expected instruction sequence.

## Dependencies
The only source dependency is `test_sve_acle.h`, plus the file-level `check-function-bodies` directive. No extra architecture flags are requested here, which keeps the test focused on ACLE expansion and backend code generation rather than target gating.

## Integration Points
This test integrates with GCC's SVE builtin expander, register allocator, and AArch64 assembly output matcher. It specifically exercises how overloaded `svcnt_*` calls map to the same backend pattern as the fully typed intrinsic names.

## Risks
These cases are sensitive to backend decisions about tied registers and `movprfx` insertion. A change that preserves numerical correctness but changes tie handling could break the expected assembly and reveal a regression in code quality or ACLE contract handling.

## Test/Build Signals
Success is defined entirely by `check-function-bodies` matching the per-function regex comments. There are no runtime assertions, supplemental includes, or extra compilation options beyond the normal SVE test harness.

