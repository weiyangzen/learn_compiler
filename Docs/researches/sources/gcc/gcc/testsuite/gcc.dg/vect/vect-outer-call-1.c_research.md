# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-outer-call-1.c

## Purpose
Exercises outer-loop vectorization, outer-loop SLP, or nested-loop transforms where the vectorizer must reason above the innermost loop.

## Important APIs/data structures
Visible top-level functions are `foo`. Important supporting interfaces include compiler builtins `__builtin_sqrtf`.

## Control flow
The visible control-flow skeleton contains 2 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 1 `if` branch(es). The file integrates primarily as a compile-time vectorizer probe, so the meaningful control flow is the loop pattern itself plus dump expectations.

## Dependencies
The source is largely self-contained and depends mainly on GCC builtins plus the testsuite harness semantics expressed in comments. Effective-target gating requires `vect_float`, which means the testcase is intentionally tied to vectorizer capabilities available only on certain targets or configurations. The file also injects optimization or vectorizer options through 1 inline `dg-add-options`/`dg-additional-options` directive(s). Builtin use means the frontend and middle end must preserve specific GCC intrinsic semantics while transforming the loop.

## Integration points
Explicit DejaGnu action: `compile`. Harness directives seen here include `dg-do`, `dg-require-effective-target`, `dg-additional-options`, `dg-final`. 1 dump-scan assertion(s) tie the source to specific vectorizer or optimizer diagnostics, making the file part of GCC’s regression contract rather than just a semantic test.

## Risks
The biggest maintenance risk is brittleness in dump-text matching: benign pass-manager, naming, or diagnostics changes can break the test even when generated code remains acceptable. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. This filename family is especially exposed to legality regressions because it stresses non-trivial vector control flow, predication, access patterns, or pattern recognition rather than a plain contiguous loop. Alignment and aliasing assumptions are part of the test shape, so refactoring declarations or pointer qualifiers could silently change which vector path GCC chooses.

## Test/build signals
Source metrics: 22 line(s), 499 byte(s), 2 visible loop(s), and 1 top-level function definition(s). Build mode markers: compile. Harness markers: 4 total `dg-*` line(s), 1 dump-scan assertion(s), and 1 effective-target requirement(s). Compile-time signal: success is primarily determined by whether GCC accepts the source and emits the expected vectorizer dump evidence.
