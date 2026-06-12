# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-7.c

## Purpose

This file is a compile-only regression test for GCC's `alloc_size` attribute validation and object-size based diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `test_cst`, `test_var`, `maxobjsize`, `test_range`.

- Important data structures and declarations: types/decls `typedef size_t`, top-level objects `enum { max = MAXOBJSZ }`, macros `SIZE_MAX`, `MAXOBJSZ`.

- Compiler-facing APIs/features: attributes `noipa`, builtins `__builtin_aligned_alloc`, `__builtin_alloca`, `__builtin_calloc`, `__builtin_malloc`, `__builtin_realloc`, driver options `-O1 -Wall -Walloc-size-larger-than=12345 -Wno-use-after-free`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test_cst`, `test_var`, `maxobjsize`, `test_range`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O1 -Wall -Walloc-size-larger-than=12345 -Wno-use-after-free`.

- Feature dependencies: attributes `noipa`, builtins `__builtin_aligned_alloc`, `__builtin_alloca`, `__builtin_calloc`, `__builtin_malloc`, `__builtin_realloc`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `alloc_size` attribute validation and object-size based diagnostics.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O1 -Wall -Walloc-size-larger-than=12345 -Wno-use-after-free`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x18.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
