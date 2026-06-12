# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/macsyntx.c

## Purpose
Tests macro syntax, for both definition and invocation, including:- o Full range of macro definition semantics. o No. of arguments supplied to function-like macros. o Odd GNU rest args behavior. o Macro arguments do not flow into the rest of the file. Test basic macro definition syntax. The macros are all called "foo" deliberately to provoke an (excess) redefinition warning in case the macros succeed in being entered in the macro hash table despite being an error. Split a couple of the lines to check that the errors appear on the right line (i.e. are associated with the correct token).

## Important APIs/Data Structures
- Macro definitions under test: SEMI, foo, goo, hoo, __VA_ARGS__, none, one, two.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=1, endif=1.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=12, warning=6, bogus=3.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -pedantic -std=gnu99.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "identifier"; warning: "space"; error: "expected"; error: "parameter name".

## Test/Build Signals
- File kind: .c translation unit; line count: 72.
- Harness mode: preprocess.
- Build flags: -pedantic -std=gnu99.
- Inline expected diagnostics: error=12, warning=6, bogus=3.
- Macro definitions present: 13.
