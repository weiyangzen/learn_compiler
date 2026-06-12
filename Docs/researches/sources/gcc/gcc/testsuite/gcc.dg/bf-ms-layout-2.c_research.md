# Research: sources/gcc/gcc/testsuite/gcc.dg/bf-ms-layout-2.c

## Purpose

This test is a runtime-facing check for GCC's Microsoft-compatible bit-field layout. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: types/decls `struct one`, `struct two`, `struct three`, `struct four`, `struct alignment`, `struct five`, `struct six`, `struct seven`, and 5 more, top-level objects `int d`, `unsigned char a`, `unsigned short b:7`, `char c`, `unsigned int b:7`, `short d`, and 39 more, macros `ATTR`, `LONGLONG`, `val`, `check_struct`, `check_union`, `check_struct_size`, `check_struct_off`, `check_union_size`, and 1 more.

- Compiler-facing APIs/features: attributes `ms_struct`, driver options `-D_TEST_MS_LAYOUT`.

## Control Flow

Execution starts in `main`. The body itself performs the setup, the feature exercise, and the final invariant checks.

## Dependencies

- Includes: `<stddef.h>`, `<string.h>`.

- Compiler flags/directives: `-D_TEST_MS_LAYOUT`.

- Feature dependencies: attributes `ms_struct`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Options: `-D_TEST_MS_LAYOUT`.

- Directive mix: `dg-do` x1, `dg-options` x1.
