# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/macro3.c

## Purpose
First two tests sourced from a bug report of Thomas Pornin. Varargs test source Jamie Lokier. All adapted for the testsuite by Neil Booth, Oct 2000. Tests various macro abuse is correctly expanded.

## Important APIs/Data Structures
- Macro definitions under test: c, d, a, b, apply, half, apply2.
- Function-level anchors used to force parsing or warnings: abort, exit, main.

## Control Flow
- The test harness drives the file in `run` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=1, endif=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c99.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 37.
- Harness mode: run.
- Build flags: -std=c99.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Macro definitions present: 7.
