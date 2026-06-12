# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/gcspr-1.c

## Purpose
Targets Guarded Control Stack code generation on AArch64, typically by compiling small nonlocal-control or return-protection scenarios and scanning the assembler for GCS instructions and system register traffic. Top intent comments: **foo1: ** mrs x0, s3_3_c2_c5_1 // gcspr_el0 ** ret, **foo2: ** mrs x[0-9]*, s3_3_c2_c5_1 // gcspr_el0 ** sysl xzr, #3, c7, c7, #1 // gcspopm ** mrs x[0-9]*, s3_3_c2_c5_1 // gcspr_el0 ** sub x0, x[0-9]*, x[0-9]* ** ret. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: foo1, __builtin_aarch64_gcspr, foo2, __builtin_aarch64_gcspopm. Compiler builtins used by the test: __builtin_aarch64_gcspr, __builtin_aarch64_gcspopm. AArch64-specific API/instruction vocabulary visible in the source: gcs, gcspopm, gcspr.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 2 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2 -mbranch-protection=none. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct. GCS tests are tightly tied to branch-protection options and privileged architectural register spellings, so backend mnemonic or feature-gating updates can require synchronized test edits.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2 -mbranch-protection=none. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
