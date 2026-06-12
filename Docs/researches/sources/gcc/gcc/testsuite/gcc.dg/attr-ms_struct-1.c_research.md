# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-ms_struct-1.c

## Purpose

This test is a runtime-facing check for GCC's `ms_struct` layout rules. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: types/decls `struct _struct_0`, `struct _struct_1`, `struct _struct_2`, `struct _struct_3`, `struct _struct_4`, `struct _struct_5`, `struct _struct_6`, `struct _struct_7`, and 12 more, top-level objects `char member_0`, `typedef struct _struct_0 struct_0`, `short member_1:13`, `typedef struct _struct_1 struct_1`, `double member_0`, `unsigned char member_1:8`, and 37 more, macros `ATTR`, `size_struct_0`, `size_struct_1`, `size_struct_2`, `size_struct_3`, `size_struct_4`, `size_struct_5`, `size_struct_6`, and 3 more.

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
