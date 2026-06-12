# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-nonstring.c

## Purpose

This file is a compile-only regression test for GCC's `nonstring` attribute diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `strcmp_nonstring_1`, `strcmp_nonstring_2`, `strncmp_nonstring_1`, `strncmp_nonstring_2`, `stpcpy_nonstring`, `stpncpy_nonstring`, `strchr_nonstring`, `strrchr_nonstring`, and 8 more.

- Important data structures and declarations: types/decls `typedef size_t`, `typedef va_list`, top-level objects `extern char ns5[5] NONSTRING`, macros `NONSTRING`.

- Compiler-facing APIs/features: attributes `nonstring`, builtins `__builtin_va_list`, driver options `-O2 -Wall`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `strcmp_nonstring_1`, `strcmp_nonstring_2`, `strncmp_nonstring_1`, `strncmp_nonstring_2`, `stpcpy_nonstring`, `stpncpy_nonstring`, and 10 more. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -Wall`.

- Feature dependencies: attributes `nonstring`, builtins `__builtin_va_list`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `nonstring` attribute diagnostics.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -Wall`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x1, `dg-regexp` x17.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
