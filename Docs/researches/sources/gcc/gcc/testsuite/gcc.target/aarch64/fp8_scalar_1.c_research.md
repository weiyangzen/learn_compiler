# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fp8_scalar_1.c

## Purpose
Exercises the emerging AArch64 FP8 scalar type surface, focusing on acceptance or rejection of language-level conversions and on the compiler’s handling of `mfloat8_t` declarations. Top intent comments: Test the fp8 ACLE intrinsics family., **stacktest1: ** sub sp, sp, #16 ** str b0, \[sp, 15\] ** ldr b0, \[sp, 15\] ** add sp, sp, 16 ** ret, **fp8_mov_ww: ** dup b1, v2.b\[0\] ** ret. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: stacktest1, fp8_mov_ww, volatile, fp8_mov_rw, fp8_mov_wr, fp8_mov_rr, fp8_mov_rm, fp8_mov_mr, fp8_str_r, fp8_ldr_r. AArch64-specific API/instruction vocabulary visible in the source: arm_neon.h, mfloat8_t, asm.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 1 explicit return statement(s).

## Dependencies
Direct includes: <arm_neon.h>. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2 -march=armv9.4-a+fp8. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct. ACLE type-system and intrinsic tests can age quickly as the architecture extensions evolve, especially when lane bounds, accepted conversions, or feature names are revised.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2 -march=armv9.4-a+fp8. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
