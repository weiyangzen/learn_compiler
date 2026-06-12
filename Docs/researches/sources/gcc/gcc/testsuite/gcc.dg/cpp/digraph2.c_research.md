# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/digraph2.c

## Purpose
Just simple check that digraphs are not on in c89, for both preprocessor and compiler. digraphs.c is the general test.

## Important APIs/Data Structures
- Function-level anchors used to force parsing or warnings: main.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: ifdef=1, endif=1.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c89.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "parse error|syntax error|expected"; error: "expected declaration".

## Test/Build Signals
- File kind: .c translation unit; line count: 19.
- Harness mode: compile.
- Build flags: -std=c89.
- Inline expected diagnostics: error=2.
