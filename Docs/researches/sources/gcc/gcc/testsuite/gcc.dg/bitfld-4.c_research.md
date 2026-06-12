# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-4.c

## Purpose

This test is a runtime-facing check for GCC's bit-field parsing, typing, and diagnostics. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: types/decls `struct Field_`, `struct BitField_`, `typedef c`, top-level objects `static int fail`, macros `CHECK1`, `CHECK`.

- Compiler-facing APIs/features: driver options ``.

## Control Flow

Execution starts in `main`. The body itself performs the setup, the feature exercise, and the final invariant checks.

## Dependencies

- Includes: `<limits.h>`, `<stdio.h>`.

- Compiler flags/directives: ``.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Options: ``.

- Directive mix: `dg-do` x1, `dg-options` x1.
