# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-returns-nonnull.c

## Purpose

This file is a compile-only regression test for GCC's `returns_nonnull` attribute assumptions. Its observable result is encoded in post-compilation dump or assembler scans rather than in source-level output.

## Important APIs/Data Structures

- Functions and entry points: `frnn_local_local`, `gnr_local_local`, `frnn_local_global`, `gnr_local_global`, `frnn_global_local`, `gnr_global_local`.

- Important data structures and declarations: mostly scalar declarations and inline annotations rather than reusable data structures.

- Compiler-facing APIs/features: attributes `returns_nonnull`, driver options `-Wall -fdump-tree-optimized -fdelete-null-pointer-checks`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `frnn_local_local`, `gnr_local_local`, `frnn_local_global`, `gnr_local_global`, `frnn_global_local`, `gnr_global_local`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-Wall -fdump-tree-optimized -fdelete-null-pointer-checks`.

- Feature dependencies: attributes `returns_nonnull`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `returns_nonnull` attribute assumptions.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-Wall -fdump-tree-optimized -fdelete-null-pointer-checks`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-skip-if` x1, `dg-final` x1.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
