# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/paste5.c

## Purpose
Regression test for bug in convoluted situation involving token paste plus function-like macros used outside function context. It may be easier to understand if you mentally replace 'struct' with 'A' throughout this file; 'struct' is used only to get the code to compile when preprocessed correctly. The original problem was seen in the Linux kernel and reported by Jakub Jelinek <jakub@redhat.com>; this test is synthetic.

## Important APIs/Data Structures
- Macro definitions under test: glue, struct, E, FG.
- Function-level anchors used to force parsing or warnings: B, foo, E.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "valid preprocessing token".

## Test/Build Signals
- File kind: .c translation unit; line count: 24.
- Harness mode: compile.
- Inline expected diagnostics: error=1.
- Macro definitions present: 4.
