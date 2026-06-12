# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ldar_2.c

## Purpose
Exercises AArch64 load/store formation and pairing decisions, checking whether GCC chooses specific `ldr`/`ldp`/`stp`/`ldapr`-family instructions for a carefully shaped access pattern. Top intent comments: Test that the zero-extending patterns for LDAR are used.. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: __atomic_load_n. File-scope state and declaration anchors: v_uint8_t, v_uint16_t, v_uint32_t, v_uint64_t. Preprocessor macros/constants: FUNC.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 1 explicit return statement(s).

## Dependencies
Direct includes: <stdint.h>. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: /* { dg-final { scan-assembler-not {and\tw[0-9+], w[0-9]+, 255} } } */, /* { dg-final { scan-assembler-not {uxtw\tx[0-9+], w[0-9]+} } } */. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2. The file contains 2 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
