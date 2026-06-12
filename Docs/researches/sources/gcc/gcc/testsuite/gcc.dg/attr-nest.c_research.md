# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-nest.c

## Purpose

This file is a compile-only regression test for GCC's nested function/static chain attribute handling. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `foo`.

- Important data structures and declarations: macros `ATTR_PRINTF`, `ATTR_USED`.

- Compiler-facing APIs/features: attributes `format`, `used`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `foo`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: attributes `format`, `used`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of nested function/static chain attribute handling.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Directive mix: `dg-do` x1, `dg-warning` x2.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
