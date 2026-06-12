# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_96-pr113136.c

## Purpose
Exercises vectorizer handling for loops that can terminate early through returns, breaks, traps, or data-dependent exits. The filename ties the testcase to historical GCC PR coverage for `pr113136`.

## Important APIs/data structures
Visible top-level functions are `_l64a_r`. File-scope fixtures or buffers include `R64_ARRAY`.

## Control flow
The visible control-flow skeleton contains 1 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 1 `if` branch(es), 1 explicit `break` exit(s). The file integrates primarily as a compile-time vectorizer probe, so the meaningful control flow is the loop pattern itself plus dump expectations.

## Dependencies
The source is largely self-contained and depends mainly on GCC builtins plus the testsuite harness semantics expressed in comments. Effective-target gating requires `vect_early_break`, `vect_int`, which means the testcase is intentionally tied to vectorizer capabilities available only on certain targets or configurations. The file also injects optimization or vectorizer options through 1 inline `dg-add-options`/`dg-additional-options` directive(s).

## Integration points
Explicit DejaGnu action: `compile`. Harness directives seen here include `dg-do`, `dg-add-options`, `dg-require-effective-target`.

## Risks
The main risk is semantic drift in the reduced reproducer: a future cleanup can accidentally change the narrow loop shape that currently exercises the intended vectorizer corner case. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. This filename family is especially exposed to legality regressions because it stresses non-trivial vector control flow, predication, access patterns, or pattern recognition rather than a plain contiguous loop.

## Test/build signals
Source metrics: 32 line(s), 768 byte(s), 1 visible loop(s), and 1 top-level function definition(s). Build mode markers: compile. Harness markers: 4 total `dg-*` line(s), 0 dump-scan assertion(s), and 2 effective-target requirement(s). Compile-time signal: success is primarily determined by whether GCC accepts the source and emits the expected vectorizer dump evidence.
