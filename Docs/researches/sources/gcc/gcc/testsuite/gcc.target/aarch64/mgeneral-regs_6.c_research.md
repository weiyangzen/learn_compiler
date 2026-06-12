# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/mgeneral-regs_6.c

## Purpose
Provides a focused GCC AArch64 backend regression or feature test using a minimal function, loop, or diagnostic trigger to pin down one code-generation or front-end behavior. Top intent comments: none. Declared DejaGnu modes: none.

## Important APIs/data structures
Functions/call targets: foo, svcreate2. Pragmas affecting optimization shape: #pragma GCC push_options, #pragma GCC target "general-regs-only", #pragma GCC pop_options.

## Control flow
The control flow is intentionally secondary to the diagnostic trigger: the file declares or writes just enough code to force parsing, overload resolution, type checking, or attribute merging down the path that should emit the expected messages. The file contains 1 explicit return statement(s).

## Dependencies
Direct includes: <arm_sve.h>. Required effective targets: none. IFUNC harness requirements: none. Additional compiler/target options: -O2 -march=armv8.2-a+sve. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: none. Skip/xfail conditions: none. Key `dg-final` scans: none. Expected diagnostics/messages: none.

## Risks
Diagnostic tests depend on message wording and exact front-end merge behavior, which makes them vulnerable to churn in parser phrasing or attribute validation ordering.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. IFUNC requirements: none. Extra build flags: -O2 -march=armv8.2-a+sve. The file contains 0 `dg-final` postconditions, 0 warning directives, 2 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
