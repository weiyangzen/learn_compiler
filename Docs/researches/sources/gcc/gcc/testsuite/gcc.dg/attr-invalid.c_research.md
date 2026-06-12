# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-invalid.c

## Purpose

This file is a compile-only regression test for GCC's rejection of invalid attribute placements. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `ATSYM`.

- Important data structures and declarations: types/decls `struct ATSYM`, `typedef ATTR`, top-level objects `static int svar ATTR`, macros `CONCAT_`, `CONCAT`, `ATTR`, `ATSYM`, `AT`.

- Compiler-facing APIs/features: attributes `AT`, driver options `-Wno-old-style-definition`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `ATSYM`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-Wno-old-style-definition`.

- Feature dependencies: attributes `AT`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of rejection of invalid attribute placements.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-Wno-old-style-definition`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x24.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
