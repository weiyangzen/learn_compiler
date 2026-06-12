# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c94-scope-1.c

## Purpose
Test :: token not in C94.

## Important APIs/Data Structures
- Macro definitions under test: CONCAT.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=iso9899:199409 -pedantic-errors.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "does not give a valid preprocessing token".

## Test/Build Signals
- File kind: .c translation unit; line count: 8.
- Harness mode: preprocess.
- Build flags: -std=iso9899:199409 -pedantic-errors.
- Inline expected diagnostics: error=1.
- Macro definitions present: 1.
