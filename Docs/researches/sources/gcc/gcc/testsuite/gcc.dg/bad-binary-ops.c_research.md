# Research: sources/gcc/gcc/testsuite/gcc.dg/bad-binary-ops.c

## Purpose

This file exercises GCC's binary operator diagnostic rendering under the DejaGNU harness. The main success criterion is the presence or absence of specific diagnostics at the annotated source locations.

## Important APIs/Data Structures

- Functions and entry points: `test_1`, `test_2`, `test_3`, `test_4`.

- Important data structures and declarations: types/decls `struct s`, `struct t`, `typedef __m128`, `typedef S`, `typedef T`, top-level objects `typedef float __m128`, `int const *ptr`, `struct s {}`, `struct t {}`, `typedef struct s S`, `typedef struct t T`.

- Compiler-facing APIs/features: driver options `-fdiagnostics-show-caret`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test_1`, `test_2`, `test_3`, `test_4`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-fdiagnostics-show-caret`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Diagnostic location tracking, rich formatting, and pragma location bookkeeping are the primary integration points.

## Risks

- Diagnostic text matching is brittle: wording churn can fail the test even when the underlying semantic behavior is unchanged.

## Test/Build Signals

- Options: `-fdiagnostics-show-caret`.

- Directive mix: `dg-options` x1, `dg-error` x4, `dg-begin-multiline-output` x4, `dg-end-multiline-output` x4.

- Validation is anchored to inline source annotations that mark the exact diagnostic sites.
