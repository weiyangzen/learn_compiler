# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/macro-exp-tracking-5.c

## Purpose
This file is a focused preprocessor regression test built around local macro definitions and directive sequencing.

## Important APIs/Data Structures
- Macro definitions under test: PASTED, call_foo.
- Function-level anchors used to force parsing or warnings: foo, bar, call_foo.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1, message=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -fshow-column -ftrack-macro-expansion.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "'variable' undeclared"; message: "in definition of macro 'call_foo'"; message: "in expansion of macro 'PASTED'".

## Test/Build Signals
- File kind: .c translation unit; line count: 18.
- Harness mode: compile.
- Build flags: -fshow-column -ftrack-macro-expansion.
- Inline expected diagnostics: error=1, message=2.
- Macro definitions present: 2.
