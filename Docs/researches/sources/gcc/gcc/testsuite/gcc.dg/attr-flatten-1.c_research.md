# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-flatten-1.c

## Purpose

This file exercises GCC's `flatten` attribute inlining behavior under the DejaGNU harness. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `fn1`, `fn1a`, `test`.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: attributes `flatten`, `alias`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `fn1`, `fn1a`, `test`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: attributes `flatten`, `alias`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `flatten` attribute inlining behavior.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Directive mix: `dg-warning` x1, `dg-require-alias` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
