# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-1.c

## Purpose

This file exercises GCC's bit-field parsing, typing, and diagnostics under the DejaGNU harness. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: types/decls `struct bf1`, `enum foo`, `typedef ui`, top-level objects `enum foo {e1 = 0, e2, e3, e4, e5}`, `int x`, `typedef unsigned int ui`, `unsigned int : 5`.

- Compiler-facing APIs/features: driver options `-pedantic -std=gnu89`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-pedantic -std=gnu89`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Options: `-pedantic -std=gnu89`.

- Directive mix: `dg-options` x1, `dg-warning` x4, `dg-error` x7, `dg-bogus` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
