# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/named-universal-char-escape-2.c

## Purpose
P2071R2 - Named universal character escapes.

## Important APIs/Data Structures
- Compiler-provided identifiers exercised: __CHAR32_TYPE__.
- Type aliases declared locally: __CHAR32_TYPE__ char32_t.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=gnu99 -Wno-c++-compat -pedantic-errors.
- Target capability gates: wchar.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "named universal character escapes are only valid in".

## Test/Build Signals
- File kind: .c translation unit; line count: 8.
- Harness mode: compile.
- Build flags: -std=gnu99 -Wno-c++-compat -pedantic-errors.
- Effective-target requirements: wchar.
- Inline expected diagnostics: error=1.
