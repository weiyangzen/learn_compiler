# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/composite-type.c

## Purpose
C99 6.2.7: Compatible type and composite type.

## Important APIs/Data Structures
- Functions/helpers: DECIMAL_COMPOSITE_DECL, DECIMAL_COMPOSITE_TEST
- Macros: DECIMAL_COMPOSITE_DECL, DECIMAL_COMPOSITE_TEST

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -std=gnu17 -fpermissive -O -Wall -ftrack-macro-expansion=0.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -std=gnu17 -fpermissive -O -Wall -ftrack-macro-expansion=0.
- Diagnostics encoded in source: 3 expected error annotation(s), 3 expected warning annotation(s), 3 expected message annotation(s).
