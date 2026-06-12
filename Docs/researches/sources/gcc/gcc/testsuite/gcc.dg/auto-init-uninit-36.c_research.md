# Research: sources/gcc/gcc/testsuite/gcc.dg/auto-init-uninit-36.c

## Purpose

This file is a compile-only regression test for GCC's `-ftrivial-auto-var-init` behavior and warning interactions. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `nowarn_array_memcpy`, `nowarn_array_plus_cst_memcpy`, `nowarn_array_plus_var_memcpy`, `nowarn_array_assign_memcpy`, `nowarn_array_init_memcpy`, `nowarn_array_compound_memcpy`, `memcpy`, `nowarn_struct_assign_memcpy`, and 18 more.

- Important data structures and declarations: types/decls `struct S`, `typedef size_t`, top-level objects `int a[2]`, `int a[3]`, `int a[4]`, `int a[4] = { 0 }`, `struct S { int a, b, c, d; } s`, `char a[8] = "012"`, and 2 more.

- Compiler-facing APIs/features: driver options `-O -Wall -ftrivial-auto-var-init=zero`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `nowarn_array_memcpy`, `nowarn_array_plus_cst_memcpy`, `nowarn_array_plus_var_memcpy`, `nowarn_array_assign_memcpy`, `nowarn_array_init_memcpy`, `nowarn_array_compound_memcpy`, and 20 more. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O -Wall -ftrivial-auto-var-init=zero`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- These cases tie front-end variable lifetime modeling to warning passes and the trivial auto-variable initialization machinery.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O -Wall -ftrivial-auto-var-init=zero`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x8.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
