# Research: sources/gcc/gcc/testsuite/gcc.dg/inline-10.c

## Purpose
Inlining regression for `inline-10.c`, preserving a specific expectation about inline expansion, visibility, or emitted diagnostics.

## Important APIs/Data Structures
- Key entry points/functions: `main`.

## Control Flow
The file is organized around `main`. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "-std=gnu99 -ffreestanding -pedantic-errors" `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "-std=gnu99 -ffreestanding -pedantic-errors" `.
- Size signal: 6 source line(s), 1 named function definition(s), 0 loop(s), 0 conditional(s).
