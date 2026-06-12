# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-if-decls-2.c

## Purpose
N3356 - if declarations. PR c/117019. This is a compile-time `c23` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Included headers or local fixtures: `"c23-if-decls-1.c"`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature.

## Dependencies
Headers or local include files: `"c23-if-decls-1.c"`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-pedantic-errors`, `-Wno-c23-c2y-compat`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c23` semantics. Local source inclusion means the test reuses sibling test fragments directly, which couples it to those files as shared fixtures.

## Risks
Cross-file fixtures introduce coupling: editing the helper file can silently alter multiple tests at once.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c23 -pedantic-errors -Wno-c23-c2y-compat`.
- Includes: `"c23-if-decls-1.c"`.
