# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/insv_2.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: none. Declared DejaGnu modes: run { target aarch64*-*-* } }.

## Important APIs/data structures
Functions/call targets: abort, bfi1, bfi2, movk, set1, set0, main. Named types and aggregates: bitfield, bitfield.

## Control flow
Execution is self-checking: `main`-style entry points seed inputs, call the target function or mutate the targeted state, and return nonzero or invoke abort-style failure paths when the backend or runtime behavior is wrong. Visible structured control includes 5 `if` branch(es). The file contains 6 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: aarch64_big_endian }. IFUNC harness requirements: none. Additional compiler/target options: -O2 --save-temps -fno-inline. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: run { target aarch64*-*-* } }. Skip/xfail conditions: none. Key `dg-final` scans: bfi\tx\[0-9\]+, x\[0-9\]+, 56, 8, bfi\tx\[0-9\]+, x\[0-9\]+, 43, 5, movk\tx\[0-9\]+, 0x1d6b, lsl 16, orr\tx\[0-9\]+, x\[0-9\]+, 272678883688448, and\tx\[0-9\]+, x\[0-9\]+, -272678883688449. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: run { target aarch64*-*-* } }. Effective-target gates: aarch64_big_endian }. IFUNC requirements: none. Extra build flags: -O2 --save-temps -fno-inline. The file contains 5 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
