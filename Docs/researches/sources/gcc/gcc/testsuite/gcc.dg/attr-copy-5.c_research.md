# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-copy-5.c

## Purpose

This file is a compile-only regression test for GCC's attribute copying across declarations and aliases. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `ATTR`, `call_finline_noret`, `call_fnoret`, `alias`.

- Important data structures and declarations: macros `ATTR`.

- Compiler-facing APIs/features: attributes `__VA_ARGS__`, builtins `__builtin_abort`, driver options `-Wall`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `ATTR`, `call_finline_noret`, `call_fnoret`, `alias`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-Wall`.

- Feature dependencies: attributes `__VA_ARGS__`, builtins `__builtin_abort`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of attribute copying across declarations and aliases.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-Wall`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-require-effective-target` x1, `dg-warning` x1, `dg-require-alias` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
