# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-9.c

## Purpose

This file is a compile-only regression test for GCC's `alloc_size` attribute validation and object-size based diagnostics. Its observable result is encoded in post-compilation dump or assembler scans rather than in source-level output.

## Important APIs/Data Structures

- Functions and entry points: `test`.

- Important data structures and declarations: top-level objects `extern int x`, macros `TEST`.

- Compiler-facing APIs/features: builtins `__builtin_abort`, `__builtin_aligned_alloc`, `__builtin_alloca`, `__builtin_calloc`, `__builtin_malloc`, `__builtin_realloc`, driver options `-O2 -fdump-tree-optimized`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed. After compilation, DejaGNU also scans optimization dumps or assembler text for the expected pass output.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -fdump-tree-optimized`.

- Feature dependencies: builtins `__builtin_abort`, `__builtin_aligned_alloc`, `__builtin_alloca`, `__builtin_calloc`, `__builtin_malloc`, `__builtin_realloc`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `alloc_size` attribute validation and object-size based diagnostics.

## Risks

- Dump/assembly scans are sensitive to optimizer refactoring, pass renaming, and target-specific formatting differences.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -fdump-tree-optimized`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-final` x1.

- The file also uses `dg-final` post-processing checks, typically dump or assembler scans.
