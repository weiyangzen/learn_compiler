# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/defined-Wno-expansion-to-defined.c

## Purpose
Use of defined in different contexts. Source: Neil Booth, 29 Oct 2000, Zack Weinberg 11 Dec 2000.

## Important APIs/Data Structures
- Macro definitions under test: Z, bad0, bad1, bad2.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=4, endif=4.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit bogus=4.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -ansi -pedantic-errors -Wno-expansion-to-defined.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as bogus: "may not be portable"; bogus: "may not be portable"; bogus: "may not be portable"; bogus: "may not be portable".

## Test/Build Signals
- File kind: .c translation unit; line count: 30.
- Harness mode: preprocess.
- Build flags: -ansi -pedantic-errors -Wno-expansion-to-defined.
- Inline expected diagnostics: bogus=4.
- Macro definitions present: 4.
