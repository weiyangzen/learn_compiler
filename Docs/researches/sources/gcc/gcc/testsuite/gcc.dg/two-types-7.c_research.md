# Research: sources/gcc/gcc/testsuite/gcc.dg/two-types-7.c

## Purpose
This file is a C front-end typedef-versus-object parsing regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It isolates a small front-end, middle-end, or sanitizer behavior that previously regressed.

## Important APIs/data structures
Named data structures include structs `s`, `f`, `g`.

## Control flow
Control flow is intentionally tiny so the file isolates one syntactic or optimization issue.

## Dependencies
The file is mostly self-contained and depends more on the DejaGnu harness and GCC options than on project-local code.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
The main risk is that a compact testcase often depends on exact parsing, warning, optimizer, or ABI behavior that is easy to perturb during refactoring.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-warning`: `"no semicolon"`; `dg-error`: `"expected ';', identifier or "`, `"expected identifier "`.
