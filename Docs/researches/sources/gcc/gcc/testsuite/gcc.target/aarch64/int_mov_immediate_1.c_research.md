# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/int_mov_immediate_1.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: none. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: f1, f3, f2, f4, f5, f6, f7, f8.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 8 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: lp64 }. IFUNC harness requirements: none. Additional compiler/target options: -O3. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: mov\tw\[0-9\]+, -39322, mov\tw\[0-9\]+, 4294927974, mov\tw\[0-9\]+, 1718026239, mov\tx\[0-9\]+, -2576941057, mov\tx\[0-9\]+, -39322, mov\tx\[0-9\]+, 26214, and 7 more. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: lp64 }. IFUNC requirements: none. Extra build flags: -O3. The file contains 13 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
