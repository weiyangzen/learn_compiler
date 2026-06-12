# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/paste14-2.c

## Purpose
PR preprocessor/28709.

## Important APIs/Data Structures
- Macro definitions under test: foo, bar.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -ftrack-macro-expansion=2.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "pasting '-' and '>>'"; error: "pasting '=' and '=='".

## Test/Build Signals
- File kind: .c translation unit; line count: 11.
- Harness mode: preprocess.
- Build flags: -ftrack-macro-expansion=2.
- Inline expected diagnostics: error=2.
- Macro definitions present: 2.
