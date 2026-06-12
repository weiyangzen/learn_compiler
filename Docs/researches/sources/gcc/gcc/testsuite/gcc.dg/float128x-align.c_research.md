# Research: sources/gcc/gcc/testsuite/gcc.dg/float128x-align.c

## Purpose
Instantiates the shared alignment assertion for `_Float128x`, verifying that `max_align_t` is aligned strongly enough for that floating extension type.

## Important APIs/Data Structures
- Headers: #include "floatn-align.h"
- Macros/data definitions: WIDTH 128, EXT 1

## Control Flow
Control flow is trivial: the file defines parameters for a shared header and compilation succeeds only if the header-level assertion or declaration matching passes.

## Dependencies
- C headers directly included by the test: #include "floatn-align.h".
- DejaGnu target/config dependencies: /* { dg-add-options float128x } */ /* { dg-require-effective-target float128x } */
- Depends on `floatn-align.h` for the actual `_Static_assert` body.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- The wrapper pattern lets one shared header cover multiple `_FloatN` widths, so these files integrate by parameterizing a common test body rather than duplicating logic.

## Risks
- The main risk is overfitting to a narrow source spelling instead of the broader optimization intent being tested.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "" } */ /* { dg-add-options float128x } */
