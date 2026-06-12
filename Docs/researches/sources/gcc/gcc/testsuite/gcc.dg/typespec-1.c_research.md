# Research: sources/gcc/gcc/testsuite/gcc.dg/typespec-1.c

## Purpose
This file is a C99 type-specifier combination regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on test for valid and invalid combinations of type specifiers. This test covers combinations of the reserved word type specifiers other than _Complex and _Imaginary, and a typedef name as the first specifier only. Within those constraints, there are no GCC extensions and what is accepted should be exactly what C99 permits. All sequences are tested which do not have a shorter invalid initial subsequence. Within the given constraints, there are no valid sequences with an invalid initial subsequence. In particular, the example of PR c/4319 should be rejected unconditionally, not requiring -pedantic..

## Important APIs/data structures
Named data structures include typedefs `type`.

## Control flow
Control flow is intentionally tiny so the file isolates one syntactic or optimization issue.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
The main risk is that a compact testcase often depends on exact parsing, warning, optimizer, or ABI behavior that is easy to perturb during refactoring.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-options`: `"-std=gnu99"`; `dg-error`: `"" "void void"`, `"" "void char"`, `"" "void short"`, `"" "void int"`, `"" "void long"`, `"" "void float"`.
