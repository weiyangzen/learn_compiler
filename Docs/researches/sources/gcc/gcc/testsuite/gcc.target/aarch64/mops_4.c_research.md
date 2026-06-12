# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/mops_4.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: ** copy1: ** mov (x[0-9]+), x0 ** cpyfp \[\1\]!, \[x1\]!, x2! ** cpyfm \[\1\]!, \[x1\]!, x2! ** cpyfe \[\1\]!, \[x1\]!, x2! ** str x0, \[x3\] ** ret, ** copy2: ** mov (x[0-9]+), x1 ** cpyfp \[x0\]!, \[\1\]!, x2! ** cpyfm \[x0\]!, \[\1\]!, x2! ** cpyfe \[x0\]!, \[\1\]!, x2! ** str x1, \[x3\] ** ret, ** copy3: ** mov (x[0-9]+), x2 ** cpyfp \[x0\]!, \[x1\]!, \1! ** cpyfm \[x0\]!, \[x1\]!, \1! ** cpyfe \[x0\]!, \[x1\]!, \1! ** str x2, \[x3\] ** ret. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: copy1, __builtin_memcpy, copy2, copy3, move1, __builtin_memmove, move2, move3, set1, __builtin_memset, set2, set3, and 1 more. Compiler builtins used by the test: __builtin_memcpy, __builtin_memmove, __builtin_memset.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2 -march=armv8.6-a+mops. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2 -march=armv8.6-a+mops. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
