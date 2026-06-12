# Research: sources/gcc/gcc/testsuite/gcc.dg/c90-hexfloat-2.c

## Purpose
- This `c90-hexfloat-2.c` entry is a GCC `gcc.dg` run test focused on C90 conformance around the constructs exercised in the file. The opening comment frames it as: Test for hex floating point constants: in C99 only.  Preprocessor test.
- The harness fixes the language mode with `-std=iso9899:1990 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Macro surface: `f, l, str, xstr`.
- Callable entry points are limited to function definitions `main` and prototypes `abort, strcmp`.
- File-scope objects or declarations include `s`.
- Notable library or builtin-facing calls: `abort, strcmp`.

## Control Flow
- The control path is runtime-oriented: `main` drives the observable path; it uses 1 `if` checks, 1 `for` loops; failures terminate through runtime assertions such as `abort` or library comparisons.

## Dependencies
- Runtime/library dependencies visible in the source are `abort, strcmp`.
- Compiler-mode dependencies are encoded via `-std=iso9899:1990 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do run`, so the harness decides whether it must preprocess, compile, or execute.

## Risks
- Runtime cases also depend on target library behavior and host execution semantics, so libc or floating-point environment differences can introduce noise.

## Test/Build Signals
- Harness action: `run`.
- Compiler options: `-std=iso9899:1990 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1`.
