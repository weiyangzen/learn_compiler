# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/mops_1.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: We want to inline variable-sized memcpy. ** do_it_cpy: ** cpyfp \[x1\]\!, \[x0\]\!, x2\! ** cpyfm \[x1\]\!, \[x0\]\!, x2\! ** cpyfe \[x1\]\!, \[x0\]\!, x2\! ** ret, ** do_it_cpy_large: ** mov x2, 1024 ** cpyfp \[x1\]\!, \[x0\]!, x2\! ** cpyfm \[x1\]\!, \[x0\]!, x2\! ** cpyfe \[x1\]\!, \[x0\]\!, x2\! ** ret, ** do_it_cpy_127: ** mov x2, 127 ** cpyfp \[x1\]\!, \[x0\]!, x2\! ** cpyfm \[x1\]\!, \[x0\]!, x2\! ** cpyfe \[x1\]\!, \[x0\]\!, x2\! ** ret. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: do_it_cpy, __builtin_memcpy, do_it_cpy_large, do_it_cpy_127, do_it_cpy_128. Compiler builtins used by the test: __builtin_memcpy.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: <stdlib.h>. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2 -march=armv8.6-a+mops --param=aarch64-mops-memcpy-size-threshold=0. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2 -march=armv8.6-a+mops --param=aarch64-mops-memcpy-size-threshold=0. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
