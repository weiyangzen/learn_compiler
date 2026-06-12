# Research: sources/gcc/gcc/testsuite/gcc.dg/bad-binary-ops-no-highlight-colors.c

## Purpose

This file exercises GCC's binary operator diagnostic rendering under the DejaGNU harness. It exists to pin down front-end parsing, semantic analysis, or optimization behavior so future GCC changes do not silently regress it.

## Important APIs/Data Structures

- Functions and entry points: `test_4`.

- Important data structures and declarations: types/decls `struct s`, `struct t`, `typedef S`, `typedef T`, top-level objects `struct s {}`, `struct t {}`, `typedef struct s S`, `typedef struct t T`.

- Compiler-facing APIs/features: driver options `-fdiagnostics-show-caret -fdiagnostics-color=always -fno-diagnostics-show-highlight-colors`.

## Control Flow

There is no meaningful harness-driven runtime path beyond compiling the definitions of `test_4`. The semantic effects come from parsing declarations, folding expressions, propagating attributes, or emitting the expected diagnostics when these functions are analyzed.

## Dependencies

- Includes: none visible in this file.

- Compiler flags/directives: `-fdiagnostics-show-caret -fdiagnostics-color=always -fno-diagnostics-show-highlight-colors`.

- Feature dependencies: standard C parsing and GCC testsuite annotations.

## Integration Points

- DejaGNU `gcc.dg` harness directives govern how the file is compiled, run, and validated.

- Diagnostic location tracking, rich formatting, and pragma location bookkeeping are the primary integration points.

## Risks

- The main risk is silent front-end or optimizer drift that changes behavior without obvious source changes in the test itself.

## Test/Build Signals

- Options: `-fdiagnostics-show-caret -fdiagnostics-color=always -fno-diagnostics-show-highlight-colors`.

- Directive mix: `dg-options` x1, `dg-begin-multiline-output` x2, `dg-end-multiline-output` x2, `dg-prune-output` x2.
