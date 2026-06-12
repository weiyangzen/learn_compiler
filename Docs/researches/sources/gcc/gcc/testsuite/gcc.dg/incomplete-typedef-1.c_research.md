# Research: sources/gcc/gcc/testsuite/gcc.dg/incomplete-typedef-1.c

## Purpose
Type-system regression that checks diagnostics or acceptance rules for incomplete typedef usage.

## Important APIs/Data Structures
- Key entry points/functions: `foo`.
- Important data shapes: `S`, `U`, `TS`, `TU`.

## Control Flow
The file is organized around `foo`. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "" `, `dg-error "invalid use of incomplete typedef" `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "" `, `dg-error "invalid use of incomplete typedef" `.
- Size signal: 12 source line(s), 1 named function definition(s), 0 loop(s), 0 conditional(s).
