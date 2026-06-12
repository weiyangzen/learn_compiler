# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/movv16qi_1.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: ** fpr_to_fpr: ** sub sp, sp, #16 ** str q1, \[sp\] ** ldr q0, \[sp\] ** add sp, sp, #?16 ** ret, ** gpr_to_fpr: { target aarch64_little_endian } ** fmov d0, x0 ** fmov v0.d\[1\], x1 ** ret, ** gpr_to_fpr: { target aarch64_big_endian } ** fmov d0, x1 ** fmov v0.d\[1\], x0 ** ret. Declared DejaGnu modes: assemble }.

## Important APIs/data structures
Functions/call targets: fpr_to_fpr, gpr_to_fpr, volatile, zero_to_fpr, fpr_to_gpr, gpr_to_gpr. Named types and aggregates: q1. Attributes shaping code generation or diagnostics: vector_size(16. Pragmas affecting optimization shape: #pragma GCC target "+nothing+nosimd+fp". AArch64-specific API/instruction vocabulary visible in the source: __attribute__, asm.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 3 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O -mtune=neoverse-v1 --save-temps. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: assemble }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: assemble }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O -mtune=neoverse-v1 --save-temps. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
