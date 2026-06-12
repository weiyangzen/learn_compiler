# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/source_date_epoch-2.c

## Purpose
Make sure that SOURCE_DATE_EPOCH is only parsed once.

## Important APIs/Data Structures
- Compiler-provided identifiers exercised: SOURCE_DATE_EPOCH.
- Function-level anchors used to force parsing or warnings: main, __builtin_printf.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "environment variable 'SOURCE_DATE_EPOCH' must expand".
- Reproducible-build checks depend on environment propagation and timestamp normalization, which can fail for harness reasons unrelated to tokenization.

## Test/Build Signals
- File kind: .c translation unit; line count: 12.
- Harness mode: compile.
- Inline expected diagnostics: error=1.
