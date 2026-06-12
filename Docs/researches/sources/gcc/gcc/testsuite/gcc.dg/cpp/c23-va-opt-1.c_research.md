# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-va-opt-1.c

## Purpose
Test __VA_OPT__ and no "..." arguments in a call to a variable-arguments macro accepted for C23.

## Important APIs/Data Structures
- Macro definitions under test: CALL, M.
- Compiler-provided identifiers exercised: __VA_OPT__.
- Function-level anchors used to force parsing or warnings: CALL, M.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c23 -pedantic-errors.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 11.
- Harness mode: preprocess.
- Build flags: -std=c23 -pedantic-errors.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Macro definitions present: 2.
