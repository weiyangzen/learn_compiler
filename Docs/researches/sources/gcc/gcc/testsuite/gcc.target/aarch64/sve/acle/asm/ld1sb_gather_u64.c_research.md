# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ld1sb_gather_u64.c

## Purpose
This file validates gather loads that sign-extend bytes into the `ld1sb_gather_u64` result type family. The embedded regexes check that GCC emits ``ld1sb`` for each addressing form rather than losing the sign-extension or gather shape during lowering.

## Important APIs/Data Structures
- The file uses `TEST_LOAD_GATHER_ZS`, `TEST_LOAD_GATHER_SZ` wrappers to build gather-load functions that return a vector result after one intrinsic call.
- Wrapper signatures expose result types `svuint64_t`; source/base element types `svuint64_t`, `int8_t`; auxiliary vector operand types `svint64_t`, `svuint64_t`.
- Intrinsic families exercised in the file include `svld1sb_gather_u64base_u64`, `svld1sb_gather_u64`, `svld1sb_gather_u64base_offset_u64`, `svld1sb_gather_offset_u64`, `svld1sb_gather_s64offset_u64`, `svextw_s64_x`, `svextw_x`, `svld1sb_gather_u64offset_u64`, `svextw_u64_x`.
- Expected backend mnemonics captured by the regex comments are `ld1sb`.
- Representative wrapper names are `ld1sb_gather_u64_tied1`, `ld1sb_gather_u64_untied`, `ld1sb_gather_x0_u64_offset`, `ld1sb_gather_m1_u64_offset`, `ld1sb_gather_0_u64_offset`, `ld1sb_gather_5_u64_offset`, `... (+10 more)`.

## Control Flow
The file is a flat sequence of 16 macro-generated wrapper functions. Each wrapper has no internal branching: it prepares the result lvalue, invokes one ACLE spelling selected by the macro mode, returns the vector result, and relies on the immediately preceding comment block for the expected assembly contract.
Addressing and lowering coverage in this file includes offset-based address forms; tied and untied register-allocation cases; typed offset/index vector variants (`s64offset`, `u64offset`); explicit narrow-to-wide extension helper cases; positive boundary constants 0, 5, 31, 32; negative boundary constants -1.

## Dependencies
- Includes `test_sve_acle.h` for the shared SVE ACLE test macros and compile-mode selection logic.
- DejaGnu directives in this file: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.
- Depends on AArch64 SVE ACLE types such as `svbool_t` and the vector/scalar element types named in the wrapper macros.

## Integration Points
- Fits into GCC's `gcc.target/aarch64/sve/acle/asm` testsuite, where each wrapper function is compiled and its body is regex-matched against the adjacent comment block.
- Uses paired macro arguments to compare the fully typed intrinsic spelling against the overloaded spelling chosen in alternate compile modes.
- Exercises gather lowering paths that sit between ACLE front-end builtin mapping and AArch64 SVE addressing-mode selection in the backend.
- Defines 16 wrapper functions, giving downstream maintainers a compact matrix of address forms without introducing runtime harness code.

## Risks
- The test is assembly-regex based, so harmless instruction scheduling or register-allocation changes can break it if the regexes are narrower than the backend's legal output space.
- Gather cases are sensitive to sign/zero extension and register-tying details; a lowering change can still compile while silently choosing the wrong addressing flavor.
- There is no runtime verification, so semantic bugs that still happen to print the expected mnemonic sequence would not be caught by this file alone.

## Test/Build Signals
- Primary signal: successful compilation plus `check-function-bodies` matching for all 16 generated wrappers.
- Skip condition: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`.
- The file is compile-only; there are no runtime assertions, so build/test health is inferred entirely from target selection and assembly matching.
