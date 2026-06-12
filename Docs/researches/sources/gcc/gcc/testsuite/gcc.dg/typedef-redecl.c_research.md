# Research: sources/gcc/gcc/testsuite/gcc.dg/typedef-redecl.c

## Purpose
This file is a C front-end typedef parsing and redeclaration regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on redeclaration of typedef (invalid but accepted in system headers) causes ICE; PR 13656. Test case by Richard Sandiford <rsandifo@redhat.com>, reduced from glibc..

## Important APIs/data structures
Named data structures include typedefs `ICE`, `a`.

## Control flow
Control flow is intentionally tiny so the file isolates one syntactic or optimization issue.

## Dependencies
Direct includes: `"typedef-redecl.h"`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
The main risk is that a compact testcase often depends on exact parsing, warning, optimizer, or ABI behavior that is easy to perturb during refactoring.

## Test/build signals
The main signal is whether the testcase compiles or runs under the configured harness mode.
