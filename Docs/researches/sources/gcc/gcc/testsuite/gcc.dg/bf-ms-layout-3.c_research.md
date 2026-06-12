# Research: sources/gcc/gcc/testsuite/gcc.dg/bf-ms-layout-3.c

## Purpose

This test is a runtime-facing check for GCC's Microsoft-compatible bit-field layout. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `offs`, `main`.

- Important data structures and declarations: types/decls `struct s1_t`, `struct s2_t`, `struct s3_t`, `struct s4_t`, `struct s5_t`, top-level objects `char a`, `struct s1_t s1`, `char b`, `struct s2_t s2`, `__extension__ char a : 6`, `struct s3_t s3`, and 2 more.

- Compiler-facing APIs/features: attributes `aligned`, `ms_struct`.

## Control Flow

Execution starts in `main`. The entry point drives helper routines such as `offs` before checking invariants with `abort`/`__builtin_abort` or return values.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: default harness options plus inline `dg-*` directives.

- Feature dependencies: attributes `aligned`, `ms_struct`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Directive mix: `dg-do` x1.
