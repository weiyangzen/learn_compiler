# Research: sources/gcc/gcc/testsuite/gcc.dg/binary-constants-3.c

## Purpose

This file is a compile-only regression test for GCC's binary integer constant parsing and typing. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `foo`.

- Important data structures and declarations: macros `FOO`.

- Compiler-facing APIs/features: driver options `-std=iso9899:1999 -pedantic-errors -ftrack-macro-expansion=0`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `foo`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-std=iso9899:1999 -pedantic-errors -ftrack-macro-expansion=0`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Lexer, constant parser, and constant-folding/type-resolution logic are the key integration surfaces.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-std=iso9899:1999 -pedantic-errors -ftrack-macro-expansion=0`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-error` x2.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
