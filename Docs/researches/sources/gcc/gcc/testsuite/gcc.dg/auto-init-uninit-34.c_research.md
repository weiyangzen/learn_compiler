# Research: sources/gcc/gcc/testsuite/gcc.dg/auto-init-uninit-34.c

## Purpose

This file is a compile-only regression test for GCC's `-ftrivial-auto-var-init` behavior and warning interactions. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `nowarn_scalar`, `warn_scalar_1`, `warn_scalar_2`, `nowarn_array_init`, `warn_array_1`, `warn_array_2`.

- Important data structures and declarations: top-level objects `int i1 = 0, i2, i3 = 1, i4`, `int i2, i3 = 1, i4`, `int j1 = 0, j2, j4`, `int j3`, `int a1[4] = { 0 }, a2[5], a3[6] = { 0 }, a4[7]`, `int a2[5], a3[6] = { 0 }, a4[7]`, and 1 more, macros `RW`.

- Compiler-facing APIs/features: attributes `access`, driver options `-O -Wall -ftrivial-auto-var-init=zero`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `nowarn_scalar`, `warn_scalar_1`, `warn_scalar_2`, `nowarn_array_init`, `warn_array_1`, `warn_array_2`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-O -Wall -ftrivial-auto-var-init=zero`.

- Feature dependencies: attributes `access`.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- These cases tie front-end variable lifetime modeling to warning passes and the trivial auto-variable initialization machinery.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Primary mode: `dg-do compile`.

- Options: `-O -Wall -ftrivial-auto-var-init=zero`.

- Directive mix: `dg-do` x1, `dg-options` x1, `dg-warning` x4, `dg-message` x4.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
