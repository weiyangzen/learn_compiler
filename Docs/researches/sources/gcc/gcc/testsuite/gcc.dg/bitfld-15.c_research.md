# Research: sources/gcc/gcc/testsuite/gcc.dg/bitfld-15.c

## Purpose

This file is a compile-only regression test for GCC's bit-field parsing, typing, and diagnostics. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: no substantial local function bodies; behavior is declaration-driven.

- Important data structures and declarations: types/decls `struct t`, top-level objects `char a:4`, `char b:8`, `char c:4`.

- Compiler-facing APIs/features: attributes `packed`, driver options ``, `-mno-ms-bitfields -Wno-packed-bitfield-compat`.

## Control Flow

The file is driven almost entirely by top-level declarations or expressions. Parsing the translation unit is enough to trigger the targeted warning, error, layout rule, or constant-folding behavior, so there is effectively no runtime control flow to describe.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: ``, `-mno-ms-bitfields -Wno-packed-bitfield-compat`.

- Feature dependencies: attributes `packed`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: ``, `-mno-ms-bitfields -Wno-packed-bitfield-compat`.

- Directive mix: `dg-do` x1, `dg-options` x2, `dg-message` x1.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
