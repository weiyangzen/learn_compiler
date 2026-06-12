# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/memtag/arguments-1.c

## Purpose
Exercises AArch64 Memory Tagging Extension support, covering compile-time instrumentation choices and runtime fault behavior for tagged stack, local, or argument accesses. Top intent comments: none. Declared DejaGnu modes: compile }.

## Important APIs/data structures
AArch64-specific API/instruction vocabulary visible in the source: memtag.

## Control flow
The control flow is intentionally secondary to the diagnostic trigger: the file declares or writes just enough code to force parsing, overload resolution, type checking, or attribute merging down the path that should emit the expected messages. The file contains 0 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -fsanitize=kernel-hwaddress. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: none. Expected diagnostics/messages: .*'-fsanitize=memtag-stack' is incompatible with '-fsanitize=kernel-hwaddress'.*.

## Risks
Diagnostic tests depend on message wording and exact front-end merge behavior, which makes them vulnerable to churn in parser phrasing or attribute validation ordering. Memtag runtime tests depend on hardware/emulator support, signal delivery, and allocation granule semantics; unsupported environments are expected to xfail or skip rather than proving code generation wrong.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -fsanitize=kernel-hwaddress. The file contains 0 `dg-final` postconditions, 0 warning directives, 1 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
