# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/embed-14.c

## Purpose
This file is a focused preprocessor regression test built around local macro definitions and directive sequencing.

## Important APIs/Data Structures
- Macro definitions under test: A, B, C, D.
- Macro teardown or state mutation via: A.
- Function-level anchors used to force parsing or warnings: baz, foo, bar.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit message=2, warning=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=gnu23 -Wnonnull.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as message: "in a call to function 'foo' declared 'nonnull'"; message: "in a call to function 'bar' declared 'nonnull'"; warning: "argument \[0-9]\+ null where non-null expected"; warning: "argument \[0-9]\+ null where non-null expected".
- Embed coverage depends on external resource directories and target support; a toolchain built without matching support can fail before exercising the intended parser path.

## Test/Build Signals
- File kind: .c translation unit; line count: 24.
- Harness mode: compile.
- Build flags: -std=gnu23 -Wnonnull.
- Inline expected diagnostics: message=2, warning=2.
- Macro definitions present: 4.
