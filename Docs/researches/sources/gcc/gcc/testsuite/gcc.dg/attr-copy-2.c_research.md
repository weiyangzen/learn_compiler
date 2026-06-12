# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-copy-2.c

## Purpose

This file is a compile-only regression test for GCC's attribute copying across declarations and aliases. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `call_ref2`, `call_ref3`, `call_ref4`, `call_ref5`, `call_ref6`, `call_ref7`, `call_ref8`, `call_ref9`, and 11 more.

- Important data structures and declarations: macros `Assert`, `ATTR`.

- Compiler-facing APIs/features: builtins `__builtin___strcpy_chk`, `__builtin_object_size`, `__builtin_abort`, `__builtin_exit`, `__builtin_malloc`, driver options `-O2 -Wall -Wno-array-bounds`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `call_ref2`, `call_ref3`, `call_ref4`, `call_ref5`, `call_ref6`, `call_ref7`, and 13 more. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -Wall -Wno-array-bounds`.

- Feature dependencies: builtins `__builtin___strcpy_chk`, `__builtin_object_size`, `__builtin_abort`, `__builtin_exit`, `__builtin_malloc`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of attribute copying across declarations and aliases.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -Wall -Wno-array-bounds`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x13, `dg-message` x6, `dg-bogus` x1, `dg-require-alias` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
