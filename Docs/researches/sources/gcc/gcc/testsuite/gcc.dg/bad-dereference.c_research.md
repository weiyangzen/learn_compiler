# Research: sources/gcc/gcc/testsuite/gcc.dg/bad-dereference.c

## Purpose

This file exercises GCC's invalid dereference diagnostics under the DejaGNU harness. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `test_1`, `test_2`.

- Important data structures and declarations: types/decls `struct foo`, top-level objects `int x`.

- Compiler-facing APIs/features: driver options `-fdiagnostics-show-caret`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test_1`, `test_2`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-fdiagnostics-show-caret`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Diagnostic location tracking, rich formatting, and pragma location bookkeeping are the primary integration points.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Options: `-fdiagnostics-show-caret`.

- Directive mix: `dg-options` x1, `dg-error` x2, `dg-begin-multiline-output` x2, `dg-end-multiline-output` x2.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
