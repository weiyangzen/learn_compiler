# Research: sources/gcc/gcc/testsuite/gcc.dg/auto-init-sra-2.c

## Purpose

This file is a compile-only regression test for GCC's `-ftrivial-auto-var-init` behavior and warning interactions. Its observable result is encoded in post-compilation dump or assembler scans rather than in source-level output.

## Important APIs/Data Structures

- Functions and entry points: `foo`.

- Important data structures and declarations: types/decls `struct S`, top-level objects `int i`, `unsigned short f1`, `char f2`, `unsigned short f3, f4`, `struct S l`.

- Compiler-facing APIs/features: driver options `-O1 --param sra-max-scalarization-size-Ospeed=16 -fdump-tree-release_ssa -ftrivial-auto-var-init=pattern`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `foo`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O1 --param sra-max-scalarization-size-Ospeed=16 -fdump-tree-release_ssa -ftrivial-auto-var-init=pattern`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- These cases tie front-end variable lifetime modeling to warning passes and the trivial auto-variable initialization machinery.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O1 --param sra-max-scalarization-size-Ospeed=16 -fdump-tree-release_ssa -ftrivial-auto-var-init=pattern`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-final` x1.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
