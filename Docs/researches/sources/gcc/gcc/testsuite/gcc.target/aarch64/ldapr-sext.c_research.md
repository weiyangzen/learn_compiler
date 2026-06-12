# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ldapr-sext.c

## Purpose
Exercises AArch64 load/store formation and pairing decisions, checking whether GCC chooses specific `ldr`/`ldp`/`stp`/`ldapr`-family instructions for a carefully shaped access pattern. Top intent comments: **test_s8_s64: **... ** ldapursb x0, \[x[0-9]+\] ** ret, **test_s16_s64: **... ** ldapursh x0, \[x[0-9]+, [0-9]+\] ** ret, **test_s32_s64: **... ** ldapursw x0, \[x[0-9]+, [0-9]+\] ** ret. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: atomic_load_explicit. File-scope state and declaration anchors: u64, s64, u32, s32, u16, s16, u8, s8. Preprocessor macros/constants: TEST. Pragmas affecting optimization shape: #pragma GCC target "arch=armv8.4-a". AArch64-specific API/instruction vocabulary visible in the source: ldapur.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 1 explicit return statement(s).

## Dependencies
Direct includes: <stdatomic.h>. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2 -std=c99. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: **. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2 -std=c99. The file contains 1 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
