# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-align-1.c

## Purpose
- This `c99-align-1.c` entry is a GCC `gcc.dg` compile test focused on C99 conformance around the constructs exercised in the file. The opening comment frames it as: Test _Alignof and _Alignas not in C99.
- The harness fixes the language mode with `-std=iso9899:1999 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- File-scope objects or declarations include `a`.
- The interesting semantic surface comes from language features `_Alignas, _Alignof`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.

## Dependencies
- Compiler-mode dependencies are encoded via `-std=iso9899:1999 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Expected compiler-harness interaction is encoded through 2 expected error annotations.

## Risks
- Diagnostic matching is the main brittleness point: wording, line offsets, or pedantic classification changes can fail the test without any user-visible compiler regression.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1999 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1, dg-error=2`.
