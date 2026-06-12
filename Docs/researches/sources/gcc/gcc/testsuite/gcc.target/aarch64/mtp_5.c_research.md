# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/mtp_5.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: none. Declared DejaGnu modes: compile }.

## Important APIs/data structures
The file is mostly directive-driven; the important surface is the tested declaration or statement shape plus the DejaGnu directives that constrain compilation and postconditions.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: "mtp.c". Required effective targets: tls_native }. IFUNC harness requirements: none. Additional compiler/target options: -O -mtp=tpidrro_el0. Additional source directives: none. Local include dependencies or helper fragments: sources/gcc/gcc/testsuite/gcc.target/aarch64/mtp.c. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: /* { dg-final { scan-assembler-times {mrs\tx[0-9]+, tpidrro_el0} 1 } } */. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: tls_native }. IFUNC requirements: none. Extra build flags: -O -mtp=tpidrro_el0. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
