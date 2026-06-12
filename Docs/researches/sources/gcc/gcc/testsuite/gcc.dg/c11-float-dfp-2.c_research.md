# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-float-dfp-2.c

## Purpose
Test DFP macros not defined in <float.h> for C11.  Infinity and NaN. This is a compile-time `c11` test whose primary goal is to verify that GCC accepts or rejects the targeted construct in the expected way.

## Important APIs/Data Structures
- Included headers or local fixtures: `"c23-float-no-dfp-3.c"`.

## Control Flow
Compilation is expected to succeed cleanly, so the file mainly checks front-end acceptance, typing, and constant-expression handling for the targeted feature.

## Dependencies
Headers or local include files: `"c23-float-no-dfp-3.c"`. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c11`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do compile` and is intentionally bound to `c11` semantics. Local source inclusion means the test reuses sibling test fragments directly, which couples it to those files as shared fixtures.

## Risks
Cross-file fixtures introduce coupling: editing the helper file can silently alter multiple tests at once.

## Test/Build Signals
- Primary mode: `compile`.
- Declared options: `-std=c11`.
- Includes: `"c23-float-no-dfp-3.c"`.
