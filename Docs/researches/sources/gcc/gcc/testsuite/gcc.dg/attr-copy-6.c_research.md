# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-copy-6.c

## Purpose

This file is a compile-only regression test for GCC's attribute copying across declarations and aliases. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `reset_unit_local`, `call_fleaf_retnz`, `call_fweakref_fleaf_retnz_copy`, `fnoreturn`, `call_fnoreturn_alias`.

- Important data structures and declarations: top-level objects `static int unit_local`, `int i = unit_local`, macros `ATTR`, `ASRT`, `ASMNAME`, `ASMNAME2`, `STRING`.

- Compiler-facing APIs/features: attributes `__VA_ARGS__`, builtins `__builtin_has_attribute`, `__builtin_abort`, driver options `-O2 -Wall`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `reset_unit_local`, `call_fleaf_retnz`, `call_fweakref_fleaf_retnz_copy`, `fnoreturn`, `call_fnoreturn_alias`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2 -Wall`.

- Feature dependencies: attributes `__VA_ARGS__`, builtins `__builtin_has_attribute`, `__builtin_abort`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of attribute copying across declarations and aliases.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O2 -Wall`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-skip-if` x1, `dg-require-alias` x1, `dg-require-visibility` x1, `dg-require-weak` x1.
