# Research: sources/gcc/gcc/testsuite/gcc.dg/auto-type-1.c

## Purpose

This test is a runtime-facing check for GCC's GNU `__auto_type` deduction. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `main`.

- Important data structures and declarations: top-level objects `extern int i`, `extern char c`, `extern unsigned int u`, `extern const long long ll`, `int *aip = &ai`, `int vla[u][u]`.

- Compiler-facing APIs/features: driver options ``.

## Control Flow

Execution starts in `main`. The body itself performs the setup, the feature exercise, and the final invariant checks.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: ``.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Primary mode: `dg-do run`.

- Options: ``.

- Directive mix: `dg-do` x1, `dg-options` x1.
