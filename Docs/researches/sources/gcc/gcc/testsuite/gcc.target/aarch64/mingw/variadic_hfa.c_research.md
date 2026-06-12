# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/mingw/variadic_hfa.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: * * For aarch64-w64-mingw32 target, the Homogeneous Floating-point Aggregate * (HFA) types are not treated specially. * * This is in contrast to to aarch64-linux-gnu target where double float args * would be loaded into 64 bit D registers., ** main: ** ... ** fmov d\d+, 2.0e\+0 ** str d\d+, \[sp, \d+\] ** fmov d\d+, 1.0e\+0 ** str d\d+, \[sp, \d+\] ** fmov d\d+, 4.0e\+0 ** str d\d+, \[sp, \d+\] ** fmov d\d+, 3.0e\+0 ** str d\d+, \[sp, \d+\] ** fmov d\d+, 6.0e\+0 ** str d\d+, \[sp, \d+\] ** fmov d\d+, 5.0e\+0 ** str d\d+, \[sp, \d+\] ** fmov d\d+, 8.0e\+0 ** str d\d+, \[sp, \d+\] ** fmov d\d+, 7.0e\+0 ** str d\d+, \[sp, \d+\] ** ldp x\d+, x\d+, \[sp, \d+\] ** ldp x\d+, x\d+, \[sp, \d+\] ** ldp x\d+, x\d+, \[sp, \d+\] ** ldp x\d+, x\d+, \[sp, \d+\] ** .... Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: accumulate, va_start, va_end, main. Named types and aggregates: x. AArch64-specific API/instruction vocabulary visible in the source: ldp.

## Control flow
Execution is self-checking: `main`-style entry points seed inputs, call the target function or mutate the targeted state, and return nonzero or invoke abort-style failure paths when the backend or runtime behavior is wrong. Visible structured control includes 1 `for` loop(s). The file contains 2 explicit return statement(s).

## Dependencies
Direct includes: <stdarg.h>. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -std=c99. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -std=c99. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
