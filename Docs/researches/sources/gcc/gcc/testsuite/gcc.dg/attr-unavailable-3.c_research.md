# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-unavailable-3.c

## Purpose

This file is a compile-only regression test for GCC's `unavailable` attribute diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `f`.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: attributes `unavailable`, driver options ``.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `f`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: ``.

- Feature dependencies: attributes `unavailable`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `unavailable` attribute diagnostics.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: ``.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-error` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
