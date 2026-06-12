# Research: sources/gcc/gcc/testsuite/gcc.dg/c90-static-1.c

## Purpose
- This `c90-static-1.c` entry is a GCC `gcc.dg` compile test focused on C90 conformance around the constructs exercised in the file. The opening comment frames it as: Constraint violation (trivial case, where function is used).
- The harness fixes the language mode with `-O2 -std=iso9899:1990 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Callable entry points are limited to function definitions `g0, g1, g2, g3` and prototypes `f0, f1, f2, f3`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.

## Dependencies
- Compiler-mode dependencies are encoded via `-O2 -std=iso9899:1990 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Expected compiler-harness interaction is encoded through 3 expected error annotations.

## Risks
- Diagnostic matching is the main brittleness point: wording, line offsets, or pedantic classification changes can fail the test without any user-visible compiler regression.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-O2 -std=iso9899:1990 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1, dg-error=3`.
