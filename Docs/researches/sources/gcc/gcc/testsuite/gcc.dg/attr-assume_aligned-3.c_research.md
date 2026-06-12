# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-assume_aligned-3.c

## Purpose

This file is a compile-only regression test for GCC's `assume_aligned` attribute parsing and alignment propagation. Its observable result is encoded in post-compilation dump or assembler scans rather than in source-level output.

## Important APIs/Data Structures

- Functions and entry points: `test1`, `test2`.

- Important data structures and declarations: top-level objects `int i`.

- Compiler-facing APIs/features: attributes `__assume_aligned__`, `assume_aligned`, driver options `-O2 -fdump-tree-optimized`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test1`, `test2`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -fdump-tree-optimized`.

- Feature dependencies: attributes `__assume_aligned__`, `assume_aligned`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `assume_aligned` attribute parsing and alignment propagation.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -fdump-tree-optimized`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-final` x1.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
