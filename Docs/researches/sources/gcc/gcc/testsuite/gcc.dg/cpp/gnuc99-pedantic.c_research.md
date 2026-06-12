# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/gnuc99-pedantic.c

## Purpose
This file is for testing the preprocessor in -std=gnu99 -pedantic mode. Neil Booth, 2 Dec 2000.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=1, endif=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=gnu99 -pedantic.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 10.
- Harness mode: preprocess.
- Build flags: -std=gnu99 -pedantic.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
