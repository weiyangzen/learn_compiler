# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/memtag/vla-2.c

## Purpose
Exercises AArch64 Memory Tagging Extension support, covering compile-time instrumentation choices and runtime fault behavior for tagged stack, local, or argument accesses. Top intent comments: Testing that a function with outgoing arguments correctly decrements the stack pointer when a vararray goes out of scope., To prevent optimisation., With the below function call (the one with many arguments), some of the arguments have to be put on the stack, which means we have to reserve some space on the stack for these arguments and that the VLA is stored at a position that is not the stack pointer.. Declared DejaGnu modes: run { xfail *-*-* } }.

## Important APIs/data structures
Functions/call targets: __builtin_printf, main. Attributes shaping code generation or diagnostics: noinline. Compiler builtins used by the test: __builtin_printf. AArch64-specific API/instruction vocabulary visible in the source: memtag, mte, __attribute__.

## Control flow
Execution is self-checking: `main`-style entry points seed inputs, call the target function or mutate the targeted state, and return nonzero or invoke abort-style failure paths when the backend or runtime behavior is wrong. Visible structured control includes 1 `if` branch(es). The file contains 3 explicit return statement(s).

## Dependencies
Direct includes: "mte-sig.h". Required effective targets: memtag_exec }. IFUNC harness requirements: none. Additional compiler/target options: -O2. Additional source directives: none. Local include dependencies or helper fragments: sources/gcc/gcc/testsuite/gcc.target/aarch64/memtag/mte-sig.h. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: run { xfail *-*-* } }. Skip/xfail conditions: none. Key `dg-final` scans: none. Expected diagnostics/messages: none.

## Risks
Memtag runtime tests depend on hardware/emulator support, signal delivery, and allocation granule semantics; unsupported environments are expected to xfail or skip rather than proving code generation wrong.

## Test/build signals
Primary harness mode: run { xfail *-*-* } }. Effective-target gates: memtag_exec }. IFUNC requirements: none. Extra build flags: -O2. The file contains 0 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
