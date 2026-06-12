# Research: sources/gcc/gcc/testsuite/gcc.dg/typedef-var-2.c

## Purpose
This file is a C front-end typedef parsing and redeclaration regression test in GCC's `gcc.dg` testsuite. It is exercised in `compile` mode. It is centered on pR c/91815.

## Important APIs/data structures
Defined functions or entrypoints: `f`. Named data structures include typedefs `t`.

## Control flow
The primary definitions are `f`.

## Dependencies
External declarations or helpers: `float v`, `int t`.

## Integration points
The file integrates with GCC's DejaGnu `gcc.dg` harness through embedded `dg-*` directives. Success is primarily compilation-time, often augmented by exact diagnostics or post-pass scans. Front-end or warning integration matters because the testcase asserts specific diagnostics or the absence of bogus ones. There is no standalone harness entrypoint; the compiler pipeline itself is the subject under test.

## Risks
The main risk is that a compact testcase often depends on exact parsing, warning, optimizer, or ABI behavior that is easy to perturb during refactoring.

## Test/build signals
Key DejaGnu and build signals are `dg-do`: `compile`; `dg-error`: `"redeclared as different kind of symbol"`, `"conflicting types"`.
