# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/expr.c

## Purpose
Test we get signedness of ?: operator correct. We would skip evaluation of one argument, and might therefore not transfer its unsignedness to the result. Neil Booth, 19 Jul 2002.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=6, endif=6.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit bogus=6.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as bogus: "error"; bogus: "error"; bogus: "error"; bogus: "error".

## Test/Build Signals
- File kind: .c translation unit; line count: 35.
- Harness mode: preprocess.
- Inline expected diagnostics: bogus=6.
