# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/fpreprocessed.c

## Purpose
Source: Jason Merrill, 19 Nov 2001. We'd try and back up a token and move to a non-existent token run with -fpreprocessed on a file without a leading # line.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -fpreprocessed.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 10.
- Harness mode: preprocess.
- Build flags: -fpreprocessed.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
