# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/lr_free_1.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: none. Declared DejaGnu modes: run }.

## Important APIs/data structures
Functions/call targets: abort, dec, cal, main. AArch64-specific API/instruction vocabulary visible in the source: stp.

## Control flow
Execution is self-checking: `main`-style entry points seed inputs, call the target function or mutate the targeted state, and return nonzero or invoke abort-style failure paths when the backend or runtime behavior is wrong. Visible structured control includes 1 `if` branch(es). The file contains 3 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -fno-inline -O2 -fomit-frame-pointer -ffixed-x2 -ffixed-x3 -ffixed-x4 -ffixed-x5 -ffixed-x6 -ffixed-x7 -ffixed-x8 -ffixed-x9 -ffixed-x10 -ffixed-x11 -ffixed-x12 -ffixed-x13 -ffixed-x14 -ffixed-x15 -ffixed-x16 -ffixed-x17 -ffixed-x18 -ffixed-x19 -ffixed-x20 -ffixed-x21 -ffixed-x22 -ffixed-x23 -ffixed-x24 -ffixed-x25 -ffixed-x26 -ffixed-x27 -ffixed-28 -ffixed-29 --save-temps -mgeneral-regs-only -fno-ipa-cp -fno-schedule-fusion -fno-peephole2 --param=aarch64-stp-policy=never. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: run }. Skip/xfail conditions: none. Key `dg-final` scans: str\tx30, \\\[sp, -\[0-9\]+\\\]!, str\tw30, \\\[sp, \[0-9\]+\\\], ldr\tw30, \\\[sp, \[0-9\]+\\\], ldr\tx30, \\\[sp\\\], \[0-9\]+. Expected diagnostics/messages: none.

## Risks
Assembler-string coupling is brittle: harmless instruction scheduling, register allocation, alias spelling, or pattern-format changes can fail the test even when user-visible behavior is still correct.

## Test/build signals
Primary harness mode: run }. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -fno-inline -O2 -fomit-frame-pointer -ffixed-x2 -ffixed-x3 -ffixed-x4 -ffixed-x5 -ffixed-x6 -ffixed-x7 -ffixed-x8 -ffixed-x9 -ffixed-x10 -ffixed-x11 -ffixed-x12 -ffixed-x13 -ffixed-x14 -ffixed-x15 -ffixed-x16 -ffixed-x17 -ffixed-x18 -ffixed-x19 -ffixed-x20 -ffixed-x21 -ffixed-x22 -ffixed-x23 -ffixed-x24 -ffixed-x25 -ffixed-x26 -ffixed-x27 -ffixed-28 -ffixed-29 --save-temps -mgeneral-regs-only -fno-ipa-cp -fno-schedule-fusion -fno-peephole2 --param=aarch64-stp-policy=never. The file contains 4 `dg-final` postconditions, 0 warning directives, 0 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
