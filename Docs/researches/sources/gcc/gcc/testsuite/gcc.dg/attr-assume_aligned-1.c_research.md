# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-assume_aligned-1.c

## Purpose

This file is a compile-only regression test for GCC's `assume_aligned` attribute parsing and alignment propagation. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `test1`, `test2`.

- Important data structures and declarations: top-level objects `int i`.

- Compiler-facing APIs/features: attributes `__assume_aligned__`, driver options `-O3`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test1`, `test2`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O3`.

- Feature dependencies: attributes `__assume_aligned__`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `assume_aligned` attribute parsing and alignment propagation.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O3`.

- Directive mix: `dg-do` x1, `dg-options` x1.
