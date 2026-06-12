# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-unavailable-4.c

## Purpose

This file is a compile-only regression test for GCC's `unavailable` attribute diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `f2`, `f4`, `func1`, `func2`.

- Important data structures and declarations: types/decls `struct SS1`, `struct __attribute__`, `struct SS2`, `typedef INT1a`, `typedef field1`, top-level objects `int g1`, `int field1`, `int field3`, `int field5`, `int field7:1`, `int field9`, and 3 more.

- Compiler-facing APIs/features: attributes `unavailable`, `__unavailable__`, driver options ``.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `f2`, `f4`, `func1`, `func2`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: ``.

- Feature dependencies: attributes `unavailable`, `__unavailable__`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `unavailable` attribute diagnostics.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: ``.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-error` x23.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
