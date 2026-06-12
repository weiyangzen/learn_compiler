# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/paste6.c

## Purpose
Regression test for paste appearing at the beginning of a set of actual arguments. Original bug exposed by Linux kernel. Problem reported by Jakub Jelinek <jakub@redhat.com>.

## Important APIs/Data Structures
- Macro definitions under test: bar, baz.
- Function-level anchors used to force parsing or warnings: foo, quux.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -ftrack-macro-expansion=0.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "valid preprocessing".

## Test/Build Signals
- File kind: .c translation unit; line count: 15.
- Harness mode: compile.
- Build flags: -ftrack-macro-expansion=0.
- Inline expected diagnostics: error=1.
- Macro definitions present: 2.
