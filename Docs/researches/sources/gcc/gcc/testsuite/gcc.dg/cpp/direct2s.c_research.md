# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/direct2s.c

## Purpose
Test of prohibition on directives which result from macro expansion. Same as direct2.c, with -save-temps applied; results should be identical.

## Important APIs/Data Structures
- Macro definitions under test: HASH, HASHDEFINE, HASHINCLUDE.
- Pragmas consumed by the preprocessor: GCC dependency "direct2.c".
- Function-level anchors used to force parsing or warnings: g1, g2, f.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=7, bogus=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -save-temps -ansi -pedantic-errors -ftrack-macro-expansion=0.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "stray"; bogus: "No such"; error: "parse|syntax|expected"; error: "stray|expected".

## Test/Build Signals
- File kind: .c translation unit; line count: 43.
- Harness mode: compile.
- Build flags: -save-temps -ansi -pedantic-errors -ftrack-macro-expansion=0.
- Inline expected diagnostics: error=7, bogus=2.
- Macro definitions present: 3.
