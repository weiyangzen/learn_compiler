# Research: sources/gcc/gcc/testsuite/gcc.dg/bad-pragma-locations.c

## Purpose

This file exercises GCC's pragma location diagnostics under the DejaGNU harness. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: driver options `-fdiagnostics-show-caret`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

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

- Primary mode: `dg-do assemble`.

- Options: `-fdiagnostics-show-caret`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x10, `dg-message` x1, `dg-begin-multiline-output` x11, `dg-end-multiline-output` x11.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
