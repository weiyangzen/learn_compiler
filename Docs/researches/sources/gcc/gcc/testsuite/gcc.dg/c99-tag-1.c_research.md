# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-tag-1.c

## Purpose
- This `c99-tag-1.c` entry is a GCC `gcc.dg` compile test focused on C99 conformance around the constructs exercised in the file. The opening comment frames it as: Test for handling of tags (6.7.2.3).
- The harness fixes the language mode with `-std=iso9899:1999 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Named data structures and aliases include structs `s0, u0, e0, s2, s3, e1`, unions `s0, u0, u2, s1, s3`, enums `e2, e0, e1, u0, u2`.
- Callable entry points are limited to function definitions `foo`.
- The interesting semantic surface comes from language features `enum`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.

## Dependencies
- Compiler-mode dependencies are encoded via `-std=iso9899:1999 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Expected compiler-harness interaction is encoded through 24 expected error annotations, 23 bogus-diagnostic guards, 3 note/message checks.

## Risks
- Diagnostic matching is the main brittleness point: wording, line offsets, or pedantic classification changes can fail the test without any user-visible compiler regression.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1999 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1, dg-error=24, dg-bogus=23, dg-message=3`.
