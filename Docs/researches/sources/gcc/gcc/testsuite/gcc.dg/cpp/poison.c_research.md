# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/poison.c

## Purpose
This file exists to exercise preprocessor pragma handling and the diagnostic or include-state transitions driven by those pragmas.

## Important APIs/Data Structures
- Macro definitions under test: foo6.
- Pragmas consumed by the preprocessor: GCC poison foo; GCC poison foo2 foo3; GCC poison	foo4 	foo5; GCC poison +++	/* { dg-error "invalid" "poison non-identifier" } */; GCC poison foo6	/* { dg-warning "foo6" "poison defined macro" } */; GCC poison.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=1, ifdef=1, else=1, endif=2.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=11, warning=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "foo"; error: "foo2"; error: "foo3"; error: "foo4".

## Test/Build Signals
- File kind: .c translation unit; line count: 24.
- Harness mode: preprocess.
- Inline expected diagnostics: error=11, warning=1.
- Macro definitions present: 1.
