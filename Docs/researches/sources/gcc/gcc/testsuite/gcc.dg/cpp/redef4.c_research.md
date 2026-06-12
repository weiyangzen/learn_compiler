# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/redef4.c

## Purpose
Test redefinitions differing only in the spelling of paste and stringify tokens, whitespace around them, or the number of consecutive paste tokens.

## Important APIs/Data Structures
- Macro definitions under test: str, astr, cat, cat3.
- Macro teardown or state mutation via: str, astr, cat, cat3.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit message=130, warning=130.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: .

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as message: "previous definition"; warning: "redefined"; message: "previous definition"; warning: "redefined".

## Test/Build Signals
- File kind: .c translation unit; line count: 499.
- Harness mode: preprocess.
- Build flags: .
- Inline expected diagnostics: message=130, warning=130.
- Macro definitions present: 4.
