# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-3.c

## Purpose

This test is a runtime-facing check for GCC's bit-field parsing, typing, and diagnostics. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: types/decls `struct A`, `struct B`, `struct C`, `struct UC`, `struct D`, `struct UD`, `union UA`, `union UB`, top-level objects `char a`, `char x`, `char c`.

- Compiler-facing APIs/features: attributes `aligned`, driver options `-O2`.

## Control Flow

Execution starts in `main`. The body itself performs the setup, the feature exercise, and the final invariant checks.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O2`.

- Feature dependencies: attributes `aligned`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Options: `-O2`.

- Directive mix: `dg-do` x1, `dg-options` x1.
