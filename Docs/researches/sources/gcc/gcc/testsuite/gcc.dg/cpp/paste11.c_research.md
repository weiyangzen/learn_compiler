# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/paste11.c

## Purpose
Test correct pasting of identifiers and numbers. We can paste any number, as long as no '.', '-' or '+' appears in its spelling.

## Important APIs/Data Structures
- Macro definitions under test: glue.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=4.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "valid preprocessing tok"; error: "valid preprocessing tok"; error: "valid preprocessing tok"; error: "valid preprocessing tok".

## Test/Build Signals
- File kind: .c translation unit; line count: 15.
- Harness mode: preprocess.
- Inline expected diagnostics: error=4.
- Macro definitions present: 1.
