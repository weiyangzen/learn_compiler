# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-copy-8.c

## Purpose

This file is a compile-only regression test for GCC's attribute copying across declarations and aliases. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: types/decls `struct ATTR`, `struct B`, `struct A`, `struct C`, `typedef a`, `typedef m_pa_0`, top-level objects `struct A a`, `struct A *pa`, `extern struct A a`, `extern struct A *pa`, macros `ATTR`.

- Compiler-facing APIs/features: attributes `__VA_ARGS__`, builtins `__builtin_has_attribute`, driver options `-Wall -Wno-unused-value -Wno-int-to-pointer-cast`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-Wall -Wno-unused-value -Wno-int-to-pointer-cast`.

- Feature dependencies: attributes `__VA_ARGS__`, builtins `__builtin_has_attribute`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of attribute copying across declarations and aliases.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-Wall -Wno-unused-value -Wno-int-to-pointer-cast`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x25.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
