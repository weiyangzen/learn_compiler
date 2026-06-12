# Research: sources/gcc/gcc/testsuite/gcc.dg/bf-ms-layout-5.c

## Purpose

This test is a runtime-facing check for GCC's Microsoft-compatible bit-field layout. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: types/decls `struct S`, top-level objects `int a : 2`, `int c : 28`, `int e : 30`, `struct S s`, `int i`.

- Compiler-facing APIs/features: attributes `aligned`, `ms_struct`, builtins `__builtin_abort`.

## Control Flow

Execution starts in `main`. The body itself performs the setup, the feature exercise, and the final invariant checks.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: attributes `aligned`, `ms_struct`, builtins `__builtin_abort`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Directive mix: `dg-do` x1.
