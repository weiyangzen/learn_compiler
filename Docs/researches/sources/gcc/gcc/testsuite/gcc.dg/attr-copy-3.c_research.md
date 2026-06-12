# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-copy-3.c

## Purpose

This file is a compile-only regression test for GCC's attribute copying across declarations and aliases. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `return_current_vars`.

- Important data structures and declarations: top-level objects `int ref0`, `char xref1`, macros `ATTR`.

- Compiler-facing APIs/features: driver options `-O2 -Wall`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `return_current_vars`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -Wall`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of attribute copying across declarations and aliases.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -Wall`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x6, `dg-message` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
