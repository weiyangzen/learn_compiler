# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/paste13.c

## Purpose
This used to be recognized as a comment when lexing after pasting spellings. Neil Booth, 9 Oct 2002.

## Important APIs/Data Structures
- Macro definitions under test: a.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -ftrack-macro-expansion=0.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "valid preprocessing tok".

## Test/Build Signals
- File kind: .c translation unit; line count: 12.
- Harness mode: preprocess.
- Build flags: -ftrack-macro-expansion=0.
- Inline expected diagnostics: error=1.
- Macro definitions present: 1.
