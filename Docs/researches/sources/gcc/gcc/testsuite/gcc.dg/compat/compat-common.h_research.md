# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/compat-common.h

## Purpose
Part of GCC's compatibility harness, supplying common debug macros, cross-file ABI checks, or reusable struct/function-pointer test scaffolding for by-value calling-convention validation.

## Important APIs/Data Structures
Macro surface: `DEBUG_INIT, DEBUG_FPUTS, DEBUG_DOT, DEBUG_NL, DEBUG_FAIL, DEBUG_CHECK, DEBUG_FINI, SKIP_COMPLEX_INT, CINT, CDBL`. External contracts used by the test: `"C" void abort (void), void abort (void), int fails`. The important structures are the macro-generated test harnesses: `DEBUG_*`, `CHECKS`, `DEFS`, `INITS`, and the `TEST` templates that expand into ABI-sensitive by-value callers and checkers.

## Control Flow
These files cooperate across translation units. The harness initializes globals, passes function pointers or generated structs through many call signatures, then checks the observed values after each call or varargs extraction.

## Dependencies
Headers: `<stdio.h>, <complex.h>`. The compatibility pieces depend on cross-file linkage and the shared `compat-common.h` macros; several headers are only meaningful when included from larger ABI test drivers.

## Integration Points
Acts as the shared ABI-test support header consumed by many files under `gcc.dg/compat`, centralizing fail/abort behavior and optional verbose tracing.

## Risks
ABI tests are sensitive to calling convention, varargs lowering, complex/struct layout, and macro expansion. A subtle target ABI break may show up only as mismatched observed values in these harnesses.

## Test/Build Signals
This source has no local `dg-do` directive; it is built as part of a larger compatibility executable or included by another compatibility driver. Compatibility drivers report failures through the shared `fails` global and `DEBUG_*` macros, with non-debug mode collapsing any mismatch into `abort()`.
