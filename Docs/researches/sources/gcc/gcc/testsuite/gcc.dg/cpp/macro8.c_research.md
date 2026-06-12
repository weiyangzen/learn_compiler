# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/macro8.c

## Purpose
GCC 2.95.2 used to get the following variable argument macro expansions wrong. Source: Neil Booth, from PR 3852 with persmission. 31 Jul 2001.

## Important APIs/Data Structures
- Macro definitions under test: TEST_WORSE, TEST_BAD.
- Function-level anchors used to force parsing or warnings: abort, add, main.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=gnu89.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 29.
- Harness mode: compile.
- Build flags: -std=gnu89.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Macro definitions present: 2.
