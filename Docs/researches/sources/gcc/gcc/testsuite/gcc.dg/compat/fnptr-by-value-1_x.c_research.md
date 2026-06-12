# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/fnptr-by-value-1_x.c

## Purpose
Part of GCC's compatibility harness, supplying common debug macros, cross-file ABI checks, or reusable struct/function-pointer test scaffolding for by-value calling-convention validation.

## Important APIs/Data Structures
Defined functions: `f1, f2, checki`. External contracts used by the test: `void test1a (fpi), void test1b (fpi, int), void test1c (double, fpd), void test2a (fpi, fpd), void test2b (fpi, fpd, int), void test2c (fpi, int, fpd)`. The important structures are the macro-generated test harnesses: `DEBUG_*`, `CHECKS`, `DEFS`, `INITS`, and the `TEST` templates that expand into ABI-sensitive by-value callers and checkers.

## Control Flow
These files cooperate across translation units. The harness initializes globals, passes function pointers or generated structs through many call signatures, then checks the observed values after each call or varargs extraction.

## Dependencies
Headers: `"compat-common.h"`. The compatibility pieces depend on cross-file linkage and the shared `compat-common.h` macros; several headers are only meaningful when included from larger ABI test drivers.

## Integration Points
Forms one side of a multi-translation-unit ABI check. One side drives calls and validations, while the other side receives by-value arguments or varargs and exercises the platform calling convention.

## Risks
ABI tests are sensitive to calling convention, varargs lowering, complex/struct layout, and macro expansion. A subtle target ABI break may show up only as mismatched observed values in these harnesses.

## Test/Build Signals
This source has no local `dg-do` directive; it is built as part of a larger compatibility executable or included by another compatibility driver. Compatibility drivers report failures through the shared `fails` global and `DEBUG_*` macros, with non-debug mode collapsing any mismatch into `abort()`.
