# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c90-empty-macro-args.c

## Purpose
This file is a focused preprocessor regression test built around local macro definitions and directive sequencing.

## Important APIs/Data Structures
- Macro definitions under test: f, f2, f3, g.
- Function-level anchors used to force parsing or warnings: p, foo, f, f2, f3, g.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit warning=3.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c89 -pedantic.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as warning: "macro f2 argument 2: empty macro arguments are undefined"; warning: "macro f2 argument 2: empty macro arguments are undefined"; warning: "macro f3 argument 1: empty macro arguments are undefined".

## Test/Build Signals
- File kind: .c translation unit; line count: 19.
- Harness mode: compile.
- Build flags: -std=c89 -pedantic.
- Inline expected diagnostics: warning=3.
- Macro definitions present: 4.
