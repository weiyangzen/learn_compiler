# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/ld1_gather_f64.c

## Purpose
This file is a gather-load codegen test for the `ld1_gather_f64` family. It verifies that GCC maps several gather ACLE spellings onto the expected gather load mnemonics (`ld1d`) while preserving base-vector, base-pointer, offset, and index semantics.

## Important APIs/Data Structures
- The file uses `TEST_LOAD_GATHER_ZS`, `TEST_LOAD_GATHER_SZ` wrappers to build gather-load functions that return a vector result after one intrinsic call.
- Wrapper signatures expose result types `svfloat64_t`; source/base element types `svuint64_t`, `float64_t`; auxiliary vector operand types `svint64_t`, `svuint64_t`.
- Intrinsic families exercised in the file include `svld1_gather_u64base_f64`, `svld1_gather_f64`, `svld1_gather_u64base_offset_f64`, `svld1_gather_offset_f64`, `svld1_gather_u64base_index_f64`, `svld1_gather_index_f64`, `svld1_gather_s64offset_f64`, `svld1_gather_offset`, `svextw_s64_x`, `svextw_x`, `svld1_gather_u64offset_f64`, `svextw_u64_x`, `... (+3 more)`.
- Expected backend mnemonics captured by the regex comments are `ld1d`.
- Representative wrapper names are `ld1_gather_f64_tied1`, `ld1_gather_f64_untied`, `ld1_gather_x0_f64_offset`, `ld1_gather_m8_f64_offset`, `ld1_gather_0_f64_offset`, `ld1_gather_9_f64_offset`, `... (+31 more)`.

## Control Flow
The file is a flat sequence of 37 macro-generated wrapper functions. Each wrapper has no internal branching: it prepares the result lvalue, invokes one ACLE spelling selected by the macro mode, returns the vector result, and relies on the immediately preceding comment block for the expected assembly contract.
Addressing and lowering coverage in this file includes indexed address forms; offset-based address forms; tied and untied register-allocation cases; typed offset/index vector variants (`s64index`, `s64offset`, `u64index`, `u64offset`); explicit narrow-to-wide extension helper cases; positive boundary constants 0, 5, 9, 10, 11, 12, 13, 14, 15, 16; negative boundary constants -8, -1.

## Dependencies
- Includes `test_sve_acle.h` for the shared SVE ACLE test macros and compile-mode selection logic.
- DejaGnu directives in this file: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } }`.
- Depends on AArch64 SVE ACLE types such as `svbool_t` and the vector/scalar element types named in the wrapper macros.

## Integration Points
- Fits into GCC's `gcc.target/aarch64/sve/acle/asm` testsuite, where each wrapper function is compiled and its body is regex-matched against the adjacent comment block.
- Uses paired macro arguments to compare the fully typed intrinsic spelling against the overloaded spelling chosen in alternate compile modes.
- Exercises gather lowering paths that sit between ACLE front-end builtin mapping and AArch64 SVE addressing-mode selection in the backend.
- Defines 37 wrapper functions, giving downstream maintainers a compact matrix of address forms without introducing runtime harness code.

## Risks
- The test is assembly-regex based, so harmless instruction scheduling or register-allocation changes can break it if the regexes are narrower than the backend's legal output space.
- Gather cases are sensitive to sign/zero extension and register-tying details; a lowering change can still compile while silently choosing the wrong addressing flavor.
- There is no runtime verification, so semantic bugs that still happen to print the expected mnemonic sequence would not be caught by this file alone.

## Test/Build Signals
- Primary signal: successful compilation plus `check-function-bodies` matching for all 37 generated wrappers.
- Skip condition: `{ dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } }`.
- The file is compile-only; there are no runtime assertions, so build/test health is inferred entirely from target selection and assembly matching.
