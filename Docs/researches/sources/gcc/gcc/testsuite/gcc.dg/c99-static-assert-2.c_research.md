# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-static-assert-2.c

## Purpose
- This `c99-static-assert-2.c` entry is a GCC `gcc.dg` compile test focused on C99 conformance around the constructs exercised in the file.
- The harness fixes the language mode with `-std=c99 -pedantic`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Callable entry points are limited to prototypes `_Static_assert`.
- The interesting semantic surface comes from language features `_Static_assert`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.

## Dependencies
- Compiler-mode dependencies are encoded via `-std=c99 -pedantic`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Expected compiler-harness interaction is encoded through 1 expected warnings.

## Risks
- Diagnostic matching is the main brittleness point: wording, line offsets, or pedantic classification changes can fail the test without any user-visible compiler regression.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=c99 -pedantic`.
- Directive counts: `dg-do=1, dg-options=1, dg-warning=1`.
