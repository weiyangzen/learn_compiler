# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-malloc.c

## Purpose

This file exercises GCC's `malloc` attribute aliasing and warning behavior under the DejaGNU harness. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: types/decls `struct Type`, `struct FILE`, `typedef i`, `typedef FILE`, `typedef size_t`, top-level objects `int var`, `typedef struct Type { int i; } Type`, `typedef struct FILE FILE`, macros `A`.

- Compiler-facing APIs/features: attributes `malloc`, driver options `-Wall -ftrack-macro-expansion=0`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-Wall -ftrack-macro-expansion=0`.

- Feature dependencies: attributes `malloc`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `malloc` attribute aliasing and warning behavior.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Options: `-Wall -ftrack-macro-expansion=0`.

- Directive mix: `dg-options` x1, `dg-error` x10, `dg-message` x5.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
