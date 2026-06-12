# Research: sources/gcc/gcc/testsuite/gcc.dg/vshift-2.c

## Purpose
This file reuses `vshift-1.c` with narrower element types to extend the same shift-correctness coverage to `char` and `short`.

## Important APIs/data structures
- `#define TYPE1 char`
- `#define TYPE2 short`
- `#include "vshift-1.c"` imports the full kernel and test logic under those macro substitutions.

## Control flow
- Inherited entirely from `vshift-1.c`: initialize data, run shift kernels, compare against direct expressions, and abort on mismatch.

## Dependencies
- Depends on the same runtime helpers as `vshift-1.c`.
- Also depends on the included file remaining macro-parameterized for type substitution.

## Integration points
- Ensures the shift test matrix covers narrow integer widths without duplicating the logic.

## Risks
- Inclusion-based structure means understanding the file requires knowing it reuses `vshift-1.c`.
- Any change to the shared base file affects this test automatically.

## Test/build signals
- `dg-do run`.
- `dg-options "-O3"`.
- Runtime success is inherited from the included `vshift-1.c` logic under the narrow-type configuration.
