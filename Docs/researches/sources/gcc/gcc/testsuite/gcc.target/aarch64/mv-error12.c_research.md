# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/mv-error12.c

## Purpose
Covers AArch64 function multiversioning semantics, symbol emission, resolver synthesis, and front-end diagnostics around `target_version` declarations and definitions. Top intent comments: none. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Functions/call targets: fn2. Attributes shaping code generation or diagnostics: target_version("sve"), simd. Pragmas affecting optimization shape: #pragma omp declare simd. AArch64-specific API/instruction vocabulary visible in the source: target_version, ifunc.

## Control flow
The control flow is intentionally secondary to the diagnostic trigger: the file declares or writes just enough code to force parsing, overload resolution, type checking, or attribute merging down the path that should emit the expected messages. The file contains 3 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements:  }. Additional compiler/target options: -fopenmp. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: none. Expected diagnostics/messages: sve, .#pragma omp declare simd. cannot be used with function multi-versioning, sve, ignoring attribute .target_version. because it conflicts with attribute .omp declare simd., ignoring attribute .simd. because it conflicts with attribute .target_version..

## Risks
Diagnostic tests depend on message wording and exact front-end merge behavior, which makes them vulnerable to churn in parser phrasing or attribute validation ordering. Function multiversioning and IFUNC coverage is ABI-sensitive; resolver naming, symbol typing, and feature-priority policy changes can invalidate the assumptions encoded here.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements:  }. Extra build flags: -fopenmp. The file contains 0 `dg-final` postconditions, 2 warning directives, 1 error directives, and 0 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
