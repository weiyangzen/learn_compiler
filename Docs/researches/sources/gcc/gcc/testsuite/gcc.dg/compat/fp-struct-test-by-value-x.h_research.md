# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/fp-struct-test-by-value-x.h

## Purpose
Part of GCC's compatibility harness, supplying common debug macros, cross-file ABI checks, or reusable struct/function-pointer test scaffolding for by-value calling-convention validation.

## Important APIs/Data Structures
Macro surface: `TEST`. External contracts used by the test: `void init##TYPE (TYPE *p, MTYPE x), void checkg##TYPE (void), void \ test##TYPE (TYPE s1, TYPE s2, TYPE s3, TYPE s4, \ TYPE s5, TYPE s6, TYPE s7, TYPE s8, \ TYPE s9, TYPE s10, TYPE s11, TYPE s12, \ TYPE s13, TYPE s14, TYPE s15, TYPE s16), void testva##TYPE (int n, ...)`. The important structures are the macro-generated test harnesses: `DEBUG_*`, `CHECKS`, `DEFS`, `INITS`, and the `TEST` templates that expand into ABI-sensitive by-value callers and checkers.

## Control Flow
These files cooperate across translation units. The harness initializes globals, passes function pointers or generated structs through many call signatures, then checks the observed values after each call or varargs extraction.

## Dependencies
The compatibility pieces depend on cross-file linkage and the shared `compat-common.h` macros; several headers are only meaningful when included from larger ABI test drivers.

## Integration Points
These headers integrate by macro expansion into larger compatibility drivers, generating families of structs, initializers, checkers, and by-value tests without duplicating source.

## Risks
ABI tests are sensitive to calling convention, varargs lowering, complex/struct layout, and macro expansion. A subtle target ABI break may show up only as mismatched observed values in these harnesses.

## Test/Build Signals
This source has no local `dg-do` directive; it is built as part of a larger compatibility executable or included by another compatibility driver. Compatibility drivers report failures through the shared `fails` global and `DEBUG_*` macros, with non-debug mode collapsing any mismatch into `abort()`.
