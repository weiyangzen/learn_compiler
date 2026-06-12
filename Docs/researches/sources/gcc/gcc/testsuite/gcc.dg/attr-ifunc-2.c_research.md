# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-ifunc-2.c

## Purpose

This file exercises GCC's indirect function (`ifunc`) resolution under the DejaGNU harness. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: attributes `ifunc`, `alias`, `weak`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: attributes `ifunc`, `alias`, `weak`, target object format and linker semantics.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of indirect function (`ifunc`) resolution.

- Symbol binding, section placement, visibility, and object emission/linker-facing metadata are part of the exercised surface.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

- Object-format features may not be portable across all targets, so gating directives and target assumptions matter.

## Test/Build Signals

- Directive mix: `dg-require-ifunc` x1, `dg-error` x5, `dg-message` x3.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
