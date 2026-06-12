# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/directiv.c

## Purpose
Tests general directive syntax, and directive error recovery. Test directive name is not expanded.

## Important APIs/Data Structures
- Macro definitions under test: foo, something, something_else, some, func.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=1, ifdef=1, endif=2.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=2, warning=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -pedantic.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "invalid"; warning: "form feed"; warning: "vertical tab"; error: "unterminated argument".

## Test/Build Signals
- File kind: .c translation unit; line count: 38.
- Harness mode: preprocess.
- Build flags: -pedantic.
- Inline expected diagnostics: error=2, warning=2.
- Macro definitions present: 5.
