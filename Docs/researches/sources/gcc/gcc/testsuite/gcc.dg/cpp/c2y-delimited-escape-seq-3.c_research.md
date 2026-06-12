# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c2y-delimited-escape-seq-3.c

## Purpose
N3353 - Delimited escape sequences.

## Important APIs/Data Structures
- Compiler-provided identifiers exercised: __CHAR32_TYPE__.
- Type aliases declared locally: __CHAR32_TYPE__ char32_t.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=20.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c2y -pedantic-errors -Wno-c++-compat.
- Target capability gates: wchar.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "empty delimited escape sequence"; error: "'\\\\u\\{' not terminated with '\\}' after"; error: "is not a valid universal character"; error: "is not a valid universal character".

## Test/Build Signals
- File kind: .c translation unit; line count: 29.
- Harness mode: compile.
- Build flags: -std=c2y -pedantic-errors -Wno-c++-compat.
- Effective-target requirements: wchar.
- Inline expected diagnostics: error=20.
