# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/skipping2.c

## Purpose
Tests that excess tokens in skipped conditional blocks don't warn. Source: Neil Booth, 25 Jul 2001.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=2, else=1, endif=2.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit bogus=2, error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as bogus: "extra tokens"; bogus: "extra tokens"; error: "extra tokens".

## Test/Build Signals
- File kind: .c translation unit; line count: 14.
- Harness mode: preprocess.
- Inline expected diagnostics: bogus=2, error=1.
