# Research: sources/gcc/gcc/testsuite/gcc.dg/auto-type-2.c

## Purpose

This file is a compile-only regression test for GCC's GNU `__auto_type` deduction. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `f`.

- Important data structures and declarations: types/decls `struct s0`, top-level objects `struct s0 { int i : 1; } x`.

- Compiler-facing APIs/features: driver options ``.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `f`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: ``.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: ``.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-error` x18, `dg-message` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
