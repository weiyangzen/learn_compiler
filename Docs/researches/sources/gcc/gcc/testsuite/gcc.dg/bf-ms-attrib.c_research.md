# Research: sources/gcc/gcc/testsuite/gcc.dg/bf-ms-attrib.c

## Purpose

This test is a runtime-facing check for GCC's Microsoft bit-field attribute layout. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: types/decls `struct one_gcc`, `struct one_ms`, top-level objects `int d`, `unsigned char a`, `unsigned short b:7`, `char c`.

- Compiler-facing APIs/features: attributes `__gcc_struct__`, `__ms_struct__`, driver options `-ansi`.

## Control Flow

Execution starts in `main`. The body itself performs the setup, the feature exercise, and the final invariant checks.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-ansi`.

- Feature dependencies: attributes `__gcc_struct__`, `__ms_struct__`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Options: `-ansi`.

- Directive mix: `dg-do` x1, `dg-options` x1.
