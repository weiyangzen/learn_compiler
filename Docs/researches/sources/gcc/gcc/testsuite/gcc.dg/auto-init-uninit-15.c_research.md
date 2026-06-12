# Research: sources/gcc/gcc/testsuite/gcc.dg/auto-init-uninit-15.c

## Purpose

This file is a compile-only regression test for GCC's `-ftrivial-auto-var-init` behavior and warning interactions. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `foo`, `bar`.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: driver options `-O1 -Wuninitialized -ftrivial-auto-var-init=zero`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `foo`, `bar`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O1 -Wuninitialized -ftrivial-auto-var-init=zero`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- These cases tie front-end variable lifetime modeling to warning passes and the trivial auto-variable initialization machinery.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O1 -Wuninitialized -ftrivial-auto-var-init=zero`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x2, `dg-message` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
