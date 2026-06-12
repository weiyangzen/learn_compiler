# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/gcs-nonlocal-3.c

## Purpose
Targets Guarded Control Stack code generation on AArch64, typically by compiling small nonlocal-control or return-protection scenarios and scanning the assembler for GCS instructions and system register traffic. Top intent comments: ** bar.0: ** ... ** hint 40 // chkfeat x16 ** cbnz x16, (\.L[0-9]+) ** ... ** mrs (x[0-9]+), s3_3_c2_c5_1 // gcspr_el0 ** subs x[0-9]+, x[0-9]+, \2 ** bne (\.L[0-9]+)\n\1\: ** ... ** br x[0-9]+\n\3\: ** ... ** sysl xzr, #3, c7, c7, #1 // gcspopm ** ... ** b \1. Declared DejaGnu modes: none.

## Important APIs/data structures
Functions/call targets: run, foo, bar. AArch64-specific API/instruction vocabulary visible in the source: gcs, gcspopm, gcspr.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 2 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2 -fno-schedule-insns -fno-schedule-insns2 -mbranch-protection=gcs. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: none. Skip/xfail conditions: none. Key `dg-final` scans: **, { target. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct. GCS tests are tightly tied to branch-protection options and privileged architectural register spellings, so backend mnemonic or feature-gating updates can require synchronized test edits.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2 -fno-schedule-insns -fno-schedule-insns2 -mbranch-protection=gcs. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
