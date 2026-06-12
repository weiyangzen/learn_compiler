# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/macro6.c

## Purpose
Test that, when a macro expansion spills into the source file, we expand macros we suck in from there, as the standard clearly states they are not nested. Submitter: Neil Booth, with minor modifications to the originals. 3 Dec 2000. Source: PR 962 and Thomas Pornin.

## Important APIs/Data Structures
- Macro definitions under test: e, X, f, h.
- Function-level anchors used to force parsing or warnings: abort, main.

## Control Flow
- The test harness drives the file in `run` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 32.
- Harness mode: run.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Macro definitions present: 4.
