# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-21.c

## Purpose

This file is a compile-only regression test for GCC's bit-field parsing, typing, and diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `f`.

- Important data structures and declarations: top-level objects `const int m = 1`.

- Compiler-facing APIs/features: driver options `-O2 -pedantic-errors`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `f`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -pedantic-errors`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -pedantic-errors`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-error` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
