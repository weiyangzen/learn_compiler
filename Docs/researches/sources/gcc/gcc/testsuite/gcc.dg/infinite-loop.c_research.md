# Research: sources/gcc/gcc/testsuite/gcc.dg/infinite-loop.c

## Purpose
Optimization/analysis regression that protects GCC behavior around a provably infinite loop.

## Important APIs/Data Structures
- Key entry points/functions: `__attribute__`, `main`.

## Control Flow
The file is organized around `__attribute__`, `main`. It uses 1 loop construct(s), 2 conditional construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do link `, `dg-options "-O2" `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do link `, `dg-options "-O2" `.
- Size signal: 26 source line(s), 2 named function definition(s), 1 loop(s), 2 conditional(s).
