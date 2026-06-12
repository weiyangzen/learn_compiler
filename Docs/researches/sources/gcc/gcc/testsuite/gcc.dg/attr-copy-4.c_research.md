# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-copy-4.c

## Purpose

This file is a compile-only regression test for GCC's attribute copying across declarations and aliases. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: types/decls `struct ATTR`, `struct PackedA`, `struct PackedB`, `struct PackedMember`, `struct Unpacked`, `struct AlignedDeprecated`, `struct AlignedCopy`, `typedef i`, top-level objects `char c`, `extern const struct PackedA packed`, `struct Unpacked { int i; char c; }`, `AlignedDeprecated { char c; }`, `AlignedCopy { short s; }`, `struct AlignedCopy aligned_copy`, macros `Assert`, `ATTR`.

- Compiler-facing APIs/features: driver options `-O2 -Wall -ftrack-macro-expansion=0`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -Wall -ftrack-macro-expansion=0`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of attribute copying across declarations and aliases.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -Wall -ftrack-macro-expansion=0`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x3, `dg-error` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
