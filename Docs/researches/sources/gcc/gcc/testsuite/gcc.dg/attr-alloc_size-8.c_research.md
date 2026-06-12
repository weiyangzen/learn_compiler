# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-8.c

## Purpose

This file is a compile-only regression test for GCC's `alloc_size` attribute validation and object-size based diagnostics. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `alloc_size_limit`, `alloca_limit`, `vla_limit`, `test_alloca`, `test_vla`, `test_malloc`.

- Important data structures and declarations: types/decls `typedef size_t`.

- Compiler-facing APIs/features: builtins `__builtin_alloca`, `__builtin_malloc`, driver options `-O -Walloc-size-larger-than=123 -Walloca-larger-than=234 -Wvla-larger-than=345`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `alloc_size_limit`, `alloca_limit`, `vla_limit`, `test_alloca`, `test_vla`, `test_malloc`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O -Walloc-size-larger-than=123 -Walloca-larger-than=234 -Wvla-larger-than=345`.

- Feature dependencies: builtins `__builtin_alloca`, `__builtin_malloc`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `alloc_size` attribute validation and object-size based diagnostics.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O -Walloc-size-larger-than=123 -Walloca-larger-than=234 -Wvla-larger-than=345`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x3.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
