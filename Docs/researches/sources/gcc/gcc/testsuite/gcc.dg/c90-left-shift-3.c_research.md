# Research: sources/gcc/gcc/testsuite/gcc.dg/c90-left-shift-3.c

## Purpose
- This `c90-left-shift-3.c` entry is a GCC `gcc.dg` compile test focused on C90 conformance around the constructs exercised in the file.
- The harness fixes the language mode with `-std=iso9899:1990 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Macro surface: `INTM1`.
- Callable entry points are limited to function definitions `fn`.
- File-scope objects or declarations include `k`.
- The interesting semantic surface comes from language features `enum`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.
- Preprocessor expansion is part of the behavior under test, so the effective control flow is established by macro substitution before semantic analysis.

## Dependencies
- Compiler-mode dependencies are encoded via `-std=iso9899:1990 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.

## Risks
- The main risk is semantic drift in GCC's standards conformance rules, because these small tests usually pin one narrow interpretation of the C specification.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1990 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1`.
