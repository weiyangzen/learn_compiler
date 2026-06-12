# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/endif-pedantic2.c

## Purpose
Tests combinations of -pedantic and -Wno-endif-labels; see extratokens2.c for more general tests. Source: Phil Edwards, 25 Mar 2002. Copied from endif-pedantic1.c and modified.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=2, else=1, endif=2.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -Wno-endif-labels -pedantic-errors -Wendif-labels.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "extra tokens"; error: "extra tokens".

## Test/Build Signals
- File kind: .c translation unit; line count: 17.
- Harness mode: preprocess.
- Build flags: -Wno-endif-labels -pedantic-errors -Wendif-labels.
- Inline expected diagnostics: error=2.
