# Research: sources/gcc/gcc/testsuite/gcc.dg/c90-const-expr-9.c

## Purpose
- This `c90-const-expr-9.c` entry is a GCC `gcc.dg` compile test focused on C90 conformance around the constructs exercised in the file.
- The harness fixes the language mode with `-std=iso9899:1990 -pedantic-errors -ftrack-macro-expansion=0`, so the file is validating front-end behavior against a specific standard and pedantic diagnostic regime.

## Important APIs/Data Structures
- Macro surface: `old_offsetof`.
- Named data structures and aliases include typedefs `size_t, uintptr_t`, structs `s, t`, enums `e`.
- File-scope objects or declarations include `size_t, uintptr_t`.
- The interesting semantic surface comes from language features `enum`, compiler builtins `__builtin_offsetof`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.
- Preprocessor expansion is part of the behavior under test, so the effective control flow is established by macro substitution before semantic analysis.

## Dependencies
- Compiler-mode dependencies are encoded via `-std=iso9899:1990 -pedantic-errors -ftrack-macro-expansion=0`.

## Integration Points
- The file plugs directly into DejaGnu through `dg-do compile`, so the harness decides whether it must preprocess, compile, or execute.
- Expected compiler-harness interaction is encoded through 3 expected error annotations.

## Risks
- Diagnostic matching is the main brittleness point: wording, line offsets, or pedantic classification changes can fail the test without any user-visible compiler regression.

## Test/Build Signals
- Harness action: `compile`.
- Compiler options: `-std=iso9899:1990 -pedantic-errors -ftrack-macro-expansion=0`.
- Directive counts: `dg-do=1, dg-options=1, dg-error=3`.
