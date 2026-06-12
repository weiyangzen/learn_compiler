# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ldp_stp_unaligned_1.c

## Purpose
Exercises AArch64 load/store formation and pairing decisions, checking whether GCC chooses specific `ldr`/`ldp`/`stp`/`ldapr`-family instructions for a carefully shaped access pattern. Top intent comments: Check that we can use a REG + IMM addressing mode when moving an unaligned TImode value to and from memory.. Declared DejaGnu modes: none.

## Important APIs/data structures
Functions/call targets: bar. Named types and aggregates: foo. Attributes shaping code generation or diagnostics: packed. AArch64-specific API/instruction vocabulary visible in the source: ldp, stp, __attribute__.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: none. Skip/xfail conditions: none. Key `dg-final` scans: add\tx\[0-9\]+, x\[0-9\]+, ldp\tx\[0-9\]+, x\[0-9\], .*8, stp\tx\[0-9\]+, x\[0-9\], .*8. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2. The file contains 3 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
