# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/got_mem_hoist_1.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: The insn which loads function address from GOT table should be moved out of the loop.. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: bar, cal, foo.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. Visible structured control includes 1 `for` loop(s). The file contains 1 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: fpic }. IFUNC harness requirements: none. Additional compiler/target options: -O2 -fpic -fdump-rtl-loop2_invariant. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: Load/Store hoisted by RTL PRE already" { aarch64*-*-* } { "-mcmodel=tiny" "-mcmodel=large" } { "" } }. Key `dg-final` scans: Decided, loop2_invariant. Expected diagnostics/messages: none.

## Risks
The main maintenance risk is semantic drift between the reduced source pattern and the exact backend behavior the test was meant to pin down.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: fpic }. IFUNC requirements: none. Extra build flags: -O2 -fpic -fdump-rtl-loop2_invariant. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
