# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/pragma-float-const-decimal64-1.c

## Purpose
} }.

## Important APIs/Data Structures
- Pragmas consumed by the preprocessor: STDC FLOAT_CONST_DECIMAL64 ON	/* { dg-warning "not supported on this target" } */.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit warning=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=gnu99 -Wunknown-pragmas.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as warning: "not supported on this target".

## Test/Build Signals
- File kind: .c translation unit; line count: 5.
- Harness mode: compile.
- Build flags: -std=gnu99 -Wunknown-pragmas.
- Inline expected diagnostics: warning=1.
