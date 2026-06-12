# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/memtag/basic-3.c

## Purpose
Exercises AArch64 Memory Tagging Extension support, covering compile-time instrumentation choices and runtime fault behavior for tagged stack, local, or argument accesses. Top intent comments: 3 stack vars need 48 bytes (16 bytes granule x 3). Each granule holds the local variable stack address (8 bytes), and a padding (8 bytes). The rest of the stack holds LR and temporary varaibles (i.e., x19, x20, and x29). Expected: 3 stg to tag, 1 st2g + 1 stg to untag.. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: use, foo. AArch64-specific API/instruction vocabulary visible in the source: stp.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: /* { dg-final { scan-assembler-times {\tirg\t} 1 } } */, /* { dg-final { scan-assembler-times {\taddg\t...?} 2 } } */, /* { dg-final { scan-assembler-times {\tsubg\t...?} 3 } } */, /* { dg-final { scan-assembler-times {\tstg\t...?, \[sp, 48\]\n} 1 } } */, /* { dg-final { scan-assembler-times {\tst2g\t...?, \[sp, 32\]\n} 1 } } */, /* { dg-final { scan-assembler-times {\tstg\t...?, \[sp, 32\]\n} 1 } } */, and 3 more. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct. Memtag runtime tests depend on hardware/emulator support, signal delivery, and allocation granule semantics; unsupported environments are expected to xfail or skip rather than proving code generation wrong.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2. The file contains 9 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
