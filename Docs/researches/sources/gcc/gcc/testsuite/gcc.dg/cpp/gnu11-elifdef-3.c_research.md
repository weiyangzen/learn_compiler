# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/gnu11-elifdef-3.c

## Purpose
Test #elifdef and #elifndef in GNU11.

## Important APIs/Data Structures
- Macro definitions under test: A, M1, M2.
- Macro teardown or state mutation via: B.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=12, elifdef=5, elifndef=5, else=2, endif=12.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit warning=8.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=gnu11 -pedantic.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as warning: "'#elifdef' before C23 is a GCC extension"; warning: "'#elifndef' before C23 is a GCC extension"; warning: "'#elifdef' before C23 is a GCC extension"; warning: "'#elifndef' before C23 is a GCC extension".

## Test/Build Signals
- File kind: .c translation unit; line count: 65.
- Harness mode: preprocess.
- Build flags: -std=gnu11 -pedantic.
- Inline expected diagnostics: warning=8.
- Macro definitions present: 3.
