# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-2.c

## Purpose

This file exercises GCC's bit-field parsing, typing, and diagnostics under the DejaGNU harness. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `foo`.

- Important data structures and declarations: types/decls `struct bf`, top-level objects `unsigned int a: 2`, `int b: 2`.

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

- Directive mix: `dg-warning` x4, `dg-bogus` x2.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
