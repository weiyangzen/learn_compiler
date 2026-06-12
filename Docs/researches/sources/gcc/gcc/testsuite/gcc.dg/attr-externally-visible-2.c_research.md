# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-externally-visible-2.c

## Purpose

This file is a compile-only regression test for GCC's `externally_visible` attribute effects on symbol visibility. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `foo1`, `foo2`, `foo3`, `fn1`, `fn2`.

- Important data structures and declarations: types/decls `struct A`, top-level objects `static int bar1`.

- Compiler-facing APIs/features: attributes `externally_visible`, driver options `-O -fwhole-program`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `foo1`, `foo2`, `foo3`, `fn1`, `fn2`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O -fwhole-program`.

- Feature dependencies: attributes `externally_visible`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `externally_visible` attribute effects on symbol visibility.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O -fwhole-program`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x9.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
