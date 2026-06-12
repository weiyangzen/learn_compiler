# Research: sources/gcc/gcc/testsuite/gcc.dg/c90-func-2.c

## Purpose
- This `c90-func-2.c` entry is a GCC `gcc.dg` compile test focused on C90 conformance around the constructs exercised in the file.
- The harness fixes the language mode with `-std=iso9899:1990 -pedantic-errors`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Headers pulled in: `"c90-func-2.h"`.
- Callable entry points are limited to function definitions `foo`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.

## Dependencies
- Standard and local include dependencies: `"c90-func-2.h"`.
- Repository-local coupling is explicit through sibling includes: `c90-func-2.h`.
- Compiler-mode dependencies are encoded via `-std=iso9899:1990 -pedantic-errors`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Integration with sibling sources happens through textual inclusion of `c90-func-2.h`, so parser state and macros cross file boundaries.

## Risks
- Textual inclusion creates coupling: edits to shared headers or included `.c` fragments can shift diagnostics across multiple reports at once.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1990 -pedantic-errors`.
- Directive counts: `dg-do=1, dg-options=1`.
- Local include inputs: `c90-func-2.h`.
