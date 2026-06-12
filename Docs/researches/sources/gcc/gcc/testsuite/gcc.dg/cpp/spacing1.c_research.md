# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/spacing1.c

## Purpose
This tests correct spacing of macro expansion output, as well as the line it falls on. This is quite subtle; it involves newlines within macro arguments becoming spaces, but not if it turns out to not be a macro invocation. Also, multiple macro invocations spread across many lines. Neil Booth, 1 Dec 2000, 23 Sep 2001. The actual location of the expansion of a multi-line macro invocation is not defined: we might consider them to be in the same line as the initial token of the invocation, or as the final token of the invocation, or even anything in between. We choose to make it the initial token, such that everything that is in a logical line ends up in a single line after preprocessing.

## Important APIs/Data Structures
- Macro definitions under test: str, f, glue, EMPTY, A, B, C, D.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -P.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 66.
- Harness mode: preprocess.
- Build flags: -P.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Macro definitions present: 8.
