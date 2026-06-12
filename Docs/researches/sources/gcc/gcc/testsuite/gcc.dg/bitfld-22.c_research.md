# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-22.c

## Purpose

This file is a compile-only regression test for GCC's bit-field parsing, typing, and diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `foo`.

- Important data structures and declarations: types/decls `struct S`, top-level objects `int x:2`, `int *p2`.

- Compiler-facing APIs/features: plain C syntax plus DejaGNU annotations.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `foo`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Directive mix: `dg-do` x1, `dg-error` x3.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
