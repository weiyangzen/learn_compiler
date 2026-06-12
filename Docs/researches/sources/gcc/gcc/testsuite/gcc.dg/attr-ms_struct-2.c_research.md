# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-ms_struct-2.c

## Purpose

This test is a runtime-facing check for GCC's `ms_struct` layout rules. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: types/decls `struct _struct_0`, `typedef struct_0`, top-level objects `long  member_0   : 25 `, `short  member_1   : 6 `, `char  member_2   : 2 `, `unsigned  short  member_3   : 1 `, `unsigned  char  member_4   : 7 `, `short  member_5   : 16 `, and 3 more, macros `ATTR`, `size_struct_0`.

- Compiler-facing APIs/features: attributes `__ms_struct__`, driver options `-std=gnu99`.

## Control Flow

Execution starts in `main`. The body itself performs the setup, the feature exercise, and the final invariant checks.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-std=gnu99`.

- Feature dependencies: attributes `__ms_struct__`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Primary compiler touchpoints are the C front end's attribute parser/validator and the downstream consumers of `ms_struct` layout rules.

- Record layout code, ABI-specific bit-field packing rules, and semantic validation of widths/types are directly exercised.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Options: `-std=gnu99`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-require-effective-target` x1.
