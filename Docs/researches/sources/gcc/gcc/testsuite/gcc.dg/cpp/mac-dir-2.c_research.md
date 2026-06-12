# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/mac-dir-2.c

## Purpose
Source: Neil Booth, 26 Feb 2002. Test that we allow directives in macro arguments.

## Important APIs/Data Structures
- Macro definitions under test: f.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=1, endif=1.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "not portable".

## Test/Build Signals
- File kind: .c translation unit; line count: 14.
- Harness mode: preprocess.
- Inline expected diagnostics: error=1.
- Macro definitions present: 1.
