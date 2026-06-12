# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/multiline-2.c

## Purpose
Test that multi-line tokens are rejected by the compiler. Source: Neil Booth.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "17:missing term"; error: "missing term".

## Test/Build Signals
- File kind: .c translation unit; line count: 13.
- Harness mode: compile.
- Inline expected diagnostics: error=2.
