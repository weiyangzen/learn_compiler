# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-noipa.c

## Purpose

This file is a compile-only regression test for GCC's `noipa` interprocedural optimization suppression. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `__attribute__`, `fn3`, `fn5`, `fn6`, `fn7`, `fn10`, `fn13`, `fn15`, and 7 more.

- Important data structures and declarations: top-level objects `int var1`, `int a = var1`.

- Compiler-facing APIs/features: attributes `noipa`, `__noipa__`, `aligned`, builtins `__builtin_alloca`, driver options `-O2 -fdump-tree-optimized`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `__attribute__`, `fn3`, `fn5`, `fn6`, `fn7`, `fn10`, and 9 more. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -fdump-tree-optimized`.

- Feature dependencies: attributes `noipa`, `__noipa__`, `aligned`, builtins `__builtin_alloca`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `noipa` interprocedural optimization suppression.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -fdump-tree-optimized`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x1, `dg-final` x11.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
