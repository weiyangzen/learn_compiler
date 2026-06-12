# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/fmv_priority_error1.c

## Purpose
Exercises function multiversioning priority handling on AArch64, either by proving the generated resolver chooses the highest-priority implementation as feature bits accumulate or by checking that inconsistent priority annotations are diagnosed. Top intent comments: Value was 2, now is 1, Value was 0, now is 2. Declared DejaGnu modes: compile }.

## Important APIs/data structures
Attributes shaping code generation or diagnostics: target_version("dotprod;priority=2"), target_version("dotprod;priority=1"), target_version("dotprod"). AArch64-specific API/instruction vocabulary visible in the source: target_version, ifunc.

## Control flow
The control flow is intentionally secondary to the diagnostic trigger: the file declares or writes just enough code to force parsing, overload resolution, type checking, or attribute merging down the path that should emit the expected messages. The file contains 2 explicit return statement(s).

## Dependencies
Direct includes: none. Required effective targets: none. IFUNC harness requirements: }. Additional compiler/target options: -std=c23 -pedantic-errors. Additional source directives: none. The surrounding dependency model is GCC's DejaGnu testsuite: target predicates, scan directives, ACLE headers, and occasional common support headers do most of the integration work.

## Integration points
The file plugs into the GCC testsuite through DejaGnu directives that choose compile/assemble/run mode, gate on AArch64 feature availability, and then assert one of three outcomes: exact diagnostics, exact symbol/assembler fragments, or clean runtime completion. Harness modes: compile }. Skip/xfail conditions: none. Key `dg-final` scans: none. Expected diagnostics/messages: dotprod;priority=1, .foo \\\[\\\[target_version\\\(.dotprod;priority=1.\\\)\\\]\\\]. has an inconsistent function multi-version priority value, dotprod;priority=2, .bar \\\[\\\[target_version\\\(.dotprod;priority=2.\\\)\\\]\\\]. has an inconsistent function multi-version priority value, dotprod;priority=2, .foo \\\[\\\[target_version\\\(.dotprod;priority=2.\\\)\\\]\\\]. was previously declared here with priority value of 2, dotprod, .bar \\\[\\\[target_version\\\(.dotprod.\\\)\\\]\\\]. was previously declared here with priority value of 0.

## Risks
Diagnostic tests depend on message wording and exact front-end merge behavior, which makes them vulnerable to churn in parser phrasing or attribute validation ordering. Function multiversioning and IFUNC coverage is ABI-sensitive; resolver naming, symbol typing, and feature-priority policy changes can invalidate the assumptions encoded here.

## Test/build signals
Primary harness mode: compile }. Effective-target gates: none. IFUNC requirements: }. Extra build flags: -std=c23 -pedantic-errors. The file contains 0 `dg-final` postconditions, 0 warning directives, 2 error directives, and 2 message directives. Success is signaled by the requested compile/assemble/run stage completing and then matching any follow-up assembler, dump, or diagnostic expectations without unexpected failures.
