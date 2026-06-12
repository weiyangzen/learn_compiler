# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/defined.c

## Purpose
Tests behavior of the defined operator. Source: Neil Booth, 29 Oct 2000, Zack Weinberg 11 Dec 2000.

## Important APIs/Data Structures
- Macro definitions under test: defined, is_Z_defined, Z, bad1, bad2.
- Macro teardown or state mutation via: is_Z_defined, Z.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=13, endif=13.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=8.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "defined"; error: "may not be portable"; error: "may not be portable"; error: "may not be portable".

## Test/Build Signals
- File kind: .c translation unit; line count: 85.
- Harness mode: preprocess.
- Inline expected diagnostics: error=8.
- Macro definitions present: 5.
