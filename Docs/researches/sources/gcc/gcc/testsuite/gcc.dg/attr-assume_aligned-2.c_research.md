# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-assume_aligned-2.c

## Purpose

This file is a compile-only regression test for GCC's `assume_aligned` attribute parsing and alignment propagation. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: top-level objects `int i`.

- Compiler-facing APIs/features: attributes `assume_aligned`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: attributes `assume_aligned`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `assume_aligned` attribute parsing and alignment propagation.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Directive mix: `dg-do` x1, `dg-warning` x1, `dg-error` x2.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
