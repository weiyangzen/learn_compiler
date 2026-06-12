# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/defined-syshdr.c

## Purpose
This file is a focused preprocessor regression test built around local macro definitions and directive sequencing.

## Important APIs/Data Structures
- Macro definitions under test: defined_outside_sys_hdr, defined_inside_sys_hdr.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=3, endif=3.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit bogus=2, message=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -Wexpansion-to-defined.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as bogus: "may not be portable"; message: "may not be portable"; bogus: "may not be portable".

## Test/Build Signals
- File kind: .c translation unit; line count: 27.
- Harness mode: preprocess.
- Build flags: -Wexpansion-to-defined.
- Inline expected diagnostics: bogus=2, message=1.
- Macro definitions present: 2.
