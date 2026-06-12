# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-novector-pragma.c

## Purpose
Checks that `#pragma GCC novector` prevents vectorization even when the loop body would otherwise qualify.

## Important APIs/data structures
Visible top-level functions are `f1`, `f2`, `f3`, `f4`, `f5`, `f6`. Important supporting interfaces include pragmas `GCC ivdep`, `GCC novector`, `GCC unroll 2`.

## Control flow
The visible control-flow skeleton contains 4 `for` loop(s) and 2 `while` loop(s). The file integrates primarily as a compile-time vectorizer probe, so the meaningful control flow is the loop pattern itself plus dump expectations.

## Dependencies
The source is largely self-contained and depends mainly on GCC builtins plus the testsuite harness semantics expressed in comments. Effective-target gating requires `vect_int`, which means the testcase is intentionally tied to vectorizer capabilities available only on certain targets or configurations.

## Integration points
Explicit DejaGnu action: `compile`. Harness directives seen here include `dg-do`, `dg-require-effective-target`, `dg-final`. 1 dump-scan assertion(s) tie the source to specific vectorizer or optimizer diagnostics, making the file part of GCC’s regression contract rather than just a semantic test. The present pragmas locally shape optimization expectations, typically by forcing scalar reference loops or suppressing vectorization in validation code.

## Risks
The biggest maintenance risk is brittleness in dump-text matching: benign pass-manager, naming, or diagnostics changes can break the test even when generated code remains acceptable. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. Alignment and aliasing assumptions are part of the test shape, so refactoring declarations or pointer qualifiers could silently change which vector path GCC chooses.

## Test/build signals
Source metrics: 61 line(s), 1150 byte(s), 6 visible loop(s), and 6 top-level function definition(s). Build mode markers: compile. Harness markers: 3 total `dg-*` line(s), 1 dump-scan assertion(s), and 1 effective-target requirement(s). Compile-time signal: success is primarily determined by whether GCC accepts the source and emits the expected vectorizer dump evidence.
