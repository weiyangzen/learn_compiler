# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/escape-2.c

## Purpose
This tests various diagnostics with -pedantic about escape sequences, for both the preprocessor and the compiler. Neil Booth, 22 May 2001.

## Important APIs/Data Structures
- Function-level anchors used to force parsing or warnings: foo.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=2, endif=2.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit warning=2, bogus=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -pedantic -std=c99.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as warning: "non-ISO"; bogus: "unknown"; warning: "non-ISO"; bogus: "unknown".

## Test/Build Signals
- File kind: .c translation unit; line count: 20.
- Harness mode: compile.
- Build flags: -pedantic -std=c99.
- Inline expected diagnostics: warning=2, bogus=2.
