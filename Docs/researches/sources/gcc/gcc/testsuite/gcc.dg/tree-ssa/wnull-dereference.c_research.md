# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/wnull-dereference.c

## Purpose
This file is a tree-SSA null-dereference warning regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on pR c/16531.

## Important APIs/data structures
Defined functions or entrypoints: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`, `test9`. Named data structures include structs `t`, `t2`. Relevant macros: `NULL`. Important called APIs: `NULL`.

## Control flow
The primary definitions are `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `test8`. Conditional branches distinguish expected and regressed compiler behavior.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test. Preprocessor-visible hooks include `NULL`.

## Risks
These optimizer-facing checks are sensitive to pass scheduling, SSA simplification, and dump text churn.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-O2 -fdelete-null-pointer-checks -Wnull-dereference"`; `dg-skip-if`: `"" keeps_null_pointer_checks`; `dg-warning`: `"null"`; `dg-bogus`: `"null"`.
