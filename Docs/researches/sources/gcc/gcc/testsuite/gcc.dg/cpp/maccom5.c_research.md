# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/maccom5.c

## Purpose
This tests to make sure that C++ comments are converted to C comments when saved in the macro and copied to the output file when the macro is expanded when the -CC option is used. Jason R. Thorpe, 6 Apr 2002.

## Important APIs/Data Structures
- Macro definitions under test: def.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -CC.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 18.
- Harness mode: preprocess.
- Build flags: -CC.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Macro definitions present: 1.
