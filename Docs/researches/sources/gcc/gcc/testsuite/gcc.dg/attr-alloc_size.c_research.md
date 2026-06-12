# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size.c

## Purpose

This file is a compile-only regression test for GCC's `alloc_size` attribute validation and object-size based diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `test`.

- Important data structures and declarations: top-level objects `char *p`.

- Compiler-facing APIs/features: attributes `alloc_size`, driver options `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: `"../gcc.c-torture/execute/builtins/chk.h"`.

- Compiler flags/directives: `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.

- Feature dependencies: attributes `alloc_size`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `alloc_size` attribute validation and object-size based diagnostics.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x7.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
