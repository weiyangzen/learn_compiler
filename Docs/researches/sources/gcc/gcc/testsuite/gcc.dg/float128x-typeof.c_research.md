# Research: sources/gcc/gcc/testsuite/gcc.dg/float128x-typeof.c

## Purpose
Instantiates the shared constant-type assertions for `_Float128x`, verifying that lowercase and uppercase literal suffix forms produce the declared extension type.

## Important APIs/Data Structures
- Headers: #include "floatn-typeof.h"
- Macros/data definitions: WIDTH 128, EXT 1

## Control Flow
Control flow is trivial: the file defines parameters for a shared header and compilation succeeds only if the header-level assertion or declaration matching passes.

## Dependencies
- C headers directly included by the test: #include "floatn-typeof.h".
- DejaGnu target/config dependencies: /* { dg-add-options float128x } */ /* { dg-require-effective-target float128x } */
- Depends on `floatn-typeof.h` for the actual `typeof` declaration checks.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- The wrapper pattern lets one shared header cover multiple `_FloatN` widths, so these files integrate by parameterizing a common test body rather than duplicating logic.

## Risks
- The main risk is overfitting to a narrow source spelling instead of the broader optimization intent being tested.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "" } */ /* { dg-add-options float128x } */
