# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/gcsss-1.c

## Purpose
Targets Guarded Control Stack code generation on AArch64, typically by compiling small nonlocal-control or return-protection scenarios and scanning the assembler for GCS instructions and system register traffic. Top intent comments: **foo1: ** sys #3, c7, c7, #2, x0 // gcsss1 ** mov (x[0-9]*), 0 ** sysl \1, #3, c7, c7, #3 // gcsss2 ** ret, **foo2: ** sys #3, c7, c7, #2, x0 // gcsss1 ** mov x0, 0 ** sysl x0, #3, c7, c7, #3 // gcsss2 ** ret, **foo3: ** mov x16, 1 ** hint 40 // chkfeat x16 ** cbz x16, .* ** ret ** sys #3, c7, c7, #2, x0 // gcsss1 ** mov x0, (0|x16) ** sysl x0, #3, c7, c7, #3 // gcsss2 ** ret. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: foo1, __builtin_aarch64_gcsss, foo2, foo3. Compiler builtins used by the test: __builtin_aarch64_gcsss, __builtin_aarch64_chkfeat. AArch64-specific API/instruction vocabulary visible in the source: gcs.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. Visible structured control includes 1 `if` branch(es). The file contains 3 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2 -mbranch-protection=none. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct. GCS tests are tightly tied to branch-protection options and privileged architectural register spellings, so backend mnemonic or feature-gating updates can require synchronized test edits.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2 -mbranch-protection=none. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
