# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/digraphs.c

## Purpose
Fully test the 6 digraphs under c99 assumptions. Four are pasted, to check that digraph pasting works.

## Important APIs/Data Structures
- Macro definitions under test: puts, err.
- Function-level anchors used to force parsing or warnings: strcmp, abort, puts, glue.

## Control Flow
- The test harness drives the file in `run` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=1, ifndef=1, else=1, endif=2.
- The file uses explicit `#error`/`#warning` directives to terminate or annotate selected branches, so those directives themselves are part of the intended control flow.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c99.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 35.
- Harness mode: run.
- Build flags: -std=c99.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Macro definitions present: 2.
