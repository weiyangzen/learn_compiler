# Research: sources/gcc/gcc/testsuite/gcc.dg/bf-ms-layout-4.c

## Purpose

This file is a compile-only regression test for GCC's Microsoft-compatible bit-field layout. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: types/decls `struct test_sp1`, `struct test_sp3`, `struct test_s4`, top-level objects `int a`, `short b`, `int c`, `char d`, `int c:15`, macros `CHECK`, `offsetof`.

- Compiler-facing APIs/features: attributes `packed`, `aligned`, `ms_struct`, builtins `__builtin_offsetof`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: attributes `packed`, `aligned`, `ms_struct`, builtins `__builtin_offsetof`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Directive mix: `dg-do` x1.
