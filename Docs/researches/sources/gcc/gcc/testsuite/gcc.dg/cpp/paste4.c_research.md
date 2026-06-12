# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/paste4.c

## Purpose
Since 1.0e and + form the pasted token, 1 is a separate token and so should be output with a preceding space. The old preprocessor gets this wrong. We use -save-temps to avoid direct use of the integrated preprocessor.

## Important APIs/Data Structures
- Macro definitions under test: glue.
- Function-level anchors used to force parsing or warnings: main.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -save-temps.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "exponent|parse error|syntax error|expected".

## Test/Build Signals
- File kind: .c translation unit; line count: 17.
- Harness mode: compile.
- Build flags: -save-temps.
- Inline expected diagnostics: error=1.
- Macro definitions present: 1.
