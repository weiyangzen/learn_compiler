# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/macro-exp-tracking-2.c

## Purpose
This file is a focused preprocessor regression test built around local macro definitions and directive sequencing.

## Important APIs/Data Structures
- Macro definitions under test: OPERATE, SHIFTL, MULT.
- Function-level anchors used to force parsing or warnings: foo, MULT.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit message=4.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -ftrack-macro-expansion=1.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as message: "in definition of macro 'OPERATE'"; message: "invalid operands to binary <<"; message: "in expansion of macro 'SHIFTL'"; message: "in expansion of macro 'MULT'".

## Test/Build Signals
- File kind: .c translation unit; line count: 20.
- Harness mode: compile.
- Build flags: -ftrack-macro-expansion=1.
- Inline expected diagnostics: message=4.
- Macro definitions present: 3.
