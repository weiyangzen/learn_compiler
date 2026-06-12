# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-13.c

## Purpose

This file is a compile-only regression test for GCC's bit-field parsing, typing, and diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: types/decls `struct X`.

- Compiler-facing APIs/features: driver options ``.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `main`.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: ``.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: ``.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-error` x3.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
