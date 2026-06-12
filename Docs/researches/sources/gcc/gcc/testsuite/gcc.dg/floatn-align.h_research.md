# Research: sources/gcc/gcc/testsuite/gcc.dg/floatn-align.h

## Purpose
Provides the shared assertion body used by `_FloatN` and `_FloatNx` alignment wrapper tests.

## Important APIs/Data Structures
- Headers: #include <stddef.h>
- Macros/data definitions: CONCATX(X, Y) X ## Y, CONCAT(X, Y) CONCATX (X, Y), CONCAT3(X, Y, Z) CONCAT (CONCAT (X, Y), Z)
- Key macros synthesize type or suffix names via token pasting (`CONCAT`, `CONCAT3`, `CONCAT4`) before emitting a `_Static_assert` or matching `extern` declarations.

## Control Flow
The header has no runtime path. Macro expansion derives the target type spelling, then compilation either accepts the generated assertion/declarations or stops with a type/alignment failure.

## Dependencies
- C headers directly included by the test: #include <stddef.h>.
- Depends on wrapper translation units to define `WIDTH` and `EXT` before inclusion.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.

## Risks
- The main risk is overfitting to a narrow source spelling instead of the broader optimization intent being tested.

## Test/Build Signals
