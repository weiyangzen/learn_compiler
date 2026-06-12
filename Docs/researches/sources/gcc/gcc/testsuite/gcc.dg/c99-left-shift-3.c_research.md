# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-left-shift-3.c

## Purpose
- This `c99-left-shift-3.c` entry is a GCC `gcc.dg` compile test focused on C99 conformance around the constructs exercised in the file.
- The harness fixes the language mode with `-std=iso9899:1999 -pedantic-errors -Wno-shift-overflow`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Macro surface: `INTM1`.
- Callable entry points are limited to function definitions `fn`.
- File-scope objects or declarations include `k`.
- The interesting semantic surface comes from language features `enum`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.
- Preprocessor expansion is part of the behavior under test, so the effective control flow is established by macro substitution before semantic analysis.

## Dependencies
- Compiler-mode dependencies are encoded via `-std=iso9899:1999 -pedantic-errors -Wno-shift-overflow`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Expected compiler-harness interaction is encoded through 3 expected error annotations.

## Risks
- Diagnostic matching is the main brittleness point: wording, line offsets, or pedantic classification changes can fail the test without any user-visible compiler regression.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1999 -pedantic-errors -Wno-shift-overflow`.
- Directive counts: `dg-do=1, dg-options=1, dg-error=3`.
