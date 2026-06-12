# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-btf-type-tag-2.c

## Purpose

This file is a compile-only regression test for GCC's BTF type tag attribute emission. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: attributes `btf_type_tag`, driver options `--std=c11`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `--std=c11`.

- Feature dependencies: attributes `btf_type_tag`, BTF-capable debug-info emission.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of BTF type tag attribute emission.

- Debug info lowering must preserve the source-level tag attributes into BTF metadata as expected by the scan directives.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

- Object-format features may not be portable across all targets, so gating directives and target assumptions matter.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `--std=c11`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-error` x2.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
