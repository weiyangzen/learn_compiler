# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/memtag/alloca-3.c

## Purpose
Exercises AArch64 Memory Tagging Extension support, covering compile-time instrumentation choices and runtime fault behavior for tagged stack, local, or argument accesses. Top intent comments: With HWASAN_ALLOCA_POISON now calling irg of its own, the number of expected irg is 3, and stg/st2g is 4 (3 for tag, 1 for untag each in their respective loop).. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: use, foo. File-scope state and declaration anchors: n1, n2, n3. Compiler builtins used by the test: __builtin_alloca.

## Control flow
The file is compile-oriented: one or more small wrappers are emitted specifically to make GCC choose a particular instruction, symbol shape, or attribute expansion that DejaGnu can inspect afterward. The file contains 1 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: /* { dg-final { scan-assembler-times {\tirg\t} 3 } } */, /* { dg-final { scan-assembler-times {stg\t...?, \[...?\], 16\n} 4 } } */, /* { dg-final { scan-assembler-times {st2g\t...?, \[...?\], 32\n} 4 } } */. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct. Memtag runtime tests depend on hardware/emulator support, signal delivery, and allocation granule semantics; unsupported environments are expected to xfail or skip rather than proving code generation wrong.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2. The file contains 3 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
