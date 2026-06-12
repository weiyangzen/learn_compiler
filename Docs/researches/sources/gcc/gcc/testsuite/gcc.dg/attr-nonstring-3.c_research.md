# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-nonstring-3.c

## Purpose

This file is a compile-only regression test for GCC's `nonstring` attribute diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `strncmp_cst`, `strncmp_range`.

- Important data structures and declarations: macros `STR`, `NS`, `_CAT`, `CAT`, `UNIQ`, `T`.

- Compiler-facing APIs/features: attributes `nonstring`, driver options `-O2 -Wall -ftrack-macro-expansion=0`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `strncmp_cst`, `strncmp_range`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: `"range.h"`.

- Compiler flags/directives: `-O2 -Wall -ftrack-macro-expansion=0`.

- Feature dependencies: attributes `nonstring`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `nonstring` attribute diagnostics.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -Wall -ftrack-macro-expansion=0`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x32.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
