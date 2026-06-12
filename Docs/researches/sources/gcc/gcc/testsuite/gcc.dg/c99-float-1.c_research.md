# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-float-1.c

## Purpose
- This `c99-float-1.c` entry is a GCC `gcc.dg` preprocess test focused on C99 conformance around the constructs exercised in the file. The opening comment frames it as: Test for <float.h> C99 macros.
- The harness fixes the language mode with `-std=iso9899:1999 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Headers pulled in: `<float.h>`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.

## Dependencies
- Standard and local include dependencies: `<float.h>`.
- Compiler-mode dependencies are encoded via `-std=iso9899:1999 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do preprocess`, so the harness decides whether it must preprocess, compile, or execute.

## Risks
- The main risk is semantic drift in GCC's standards conformance rules, because these small tests usually pin one narrow interpretation of the C specification.

## Test/Build Signals
- Harness action: `preprocess`.
- Compiler options: `-std=iso9899:1999 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1`.
- Preprocessor self-checks: `40` `#error` guards.
