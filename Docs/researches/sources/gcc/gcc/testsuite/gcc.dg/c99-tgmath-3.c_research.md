# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-tgmath-3.c

## Purpose
- This `c99-tgmath-3.c` entry is a GCC `gcc.dg` compile test focused on C99 conformance around the constructs exercised in the file. The opening comment frames it as: Test for <tgmath.h> in C99.
- The harness fixes the language mode with `-std=iso9899:1999`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Headers pulled in: `<tgmath.h>`.
- Callable entry points are limited to function definitions `foo` and prototypes `exp`.
- Notable library or builtin-facing calls: `exp`.
- The interesting semantic surface comes from language features `complex`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.

## Dependencies
- Standard and local include dependencies: `<tgmath.h>`.
- Runtime/library dependencies visible in the source are `exp`.
- Harness gating requires effective targets `tgmath_h` before the test is scheduled.
- Compiler-mode dependencies are encoded via `-std=iso9899:1999`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Expected compiler-harness interaction is encoded through 1 final scan directives.

## Risks
- Effective-target gating means missing target capabilities will silently skip coverage unless the harness configuration is watched.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1999`.
- Directive counts: `dg-do=1, dg-options=1, dg-require-effective-target=1, dg-final=1`.
- Required effective targets: `tgmath_h`.
