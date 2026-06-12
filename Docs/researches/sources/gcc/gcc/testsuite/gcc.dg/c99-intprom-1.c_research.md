# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-intprom-1.c

## Purpose
- This `c99-intprom-1.c` entry is a GCC `gcc.dg` compile test focused on C99 conformance around the constructs exercised in the file. The opening comment frames it as: Test for integer promotion rules: extended to long long by C99.
- The harness fixes the language mode with `-std=iso9899:1999 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Headers pulled in: `<limits.h>`.
- Macro surface: `CHECK`.
- Callable entry points are limited to function definitions `f` and prototypes `CHECK`.
- The interesting semantic surface comes from language features `long long`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.
- Preprocessor expansion is part of the behavior under test, so the effective control flow is established by macro substitution before semantic analysis.

## Dependencies
- Standard and local include dependencies: `<limits.h>`.
- Compiler-mode dependencies are encoded via `-std=iso9899:1999 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.

## Risks
- The main risk is semantic drift in GCC's standards conformance rules, because these small tests usually pin one narrow interpretation of the C specification.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1999 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1`.
