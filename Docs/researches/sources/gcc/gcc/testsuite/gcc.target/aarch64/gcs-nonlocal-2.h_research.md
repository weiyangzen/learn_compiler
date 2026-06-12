# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/gcs-nonlocal-2.h

## Purpose
Acts as a shared helper fragment for sibling AArch64 tests, packaging reusable macros or small support routines so multiple `.c` files can exercise the same backend pattern without duplicating boilerplate. Top intent comments: none. Declared DejaGnu modes: none.

## Important APIs/data structures
Functions/call targets: longj, __builtin_longjmp, foo, bar, setj. Compiler builtins used by the test: __builtin_longjmp, __builtin_setjmp.

## Control flow
This header contributes reusable macros or support helpers rather than owning the whole test flow; consuming `.c` files instantiate its templates or call its small utilities to create concrete compile/run cases. Visible structured control includes 1 `if` branch(es). The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: none. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: none. Skip/xfail conditions: none. Key `dg-final` scans: none. Expected diagnostics/messages: none.

## Risks
Header helpers are easy to overlook during maintenance; changing a macro template can silently alter many consuming compile patterns at once.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. IFUNC requirements: none. Extra build flags: none. The file contains 0 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
