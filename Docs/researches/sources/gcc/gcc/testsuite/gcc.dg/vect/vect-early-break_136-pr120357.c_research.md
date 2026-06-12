# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_136-pr120357.c

## Purpose
Exercises vectorizer handling for loops that can terminate early through returns, breaks, traps, or data-dependent exits. The filename ties the testcase to historical GCC PR coverage for `pr120357`.

## Important APIs/data structures
Visible top-level functions are `f`. File-scope fixtures or buffers include `a`, `u`.

## Control flow
The visible control-flow skeleton contains 2 `for` loop(s) and 0 `while` loop(s). The file integrates primarily as a compile-time vectorizer probe, so the meaningful control flow is the loop pattern itself plus dump expectations.

## Dependencies
The source is largely self-contained and depends mainly on GCC builtins plus the testsuite harness semantics expressed in comments. The file also injects optimization or vectorizer options through 2 inline `dg-add-options`/`dg-additional-options` directive(s).

## Integration points
Explicit DejaGnu action: `compile`. Harness directives seen here include `dg-do`, `dg-add-options`, `dg-additional-options`.

## Risks
The main risk is semantic drift in the reduced reproducer: a future cleanup can accidentally change the narrow loop shape that currently exercises the intended vectorizer corner case. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. This filename family is especially exposed to legality regressions because it stresses non-trivial vector control flow, predication, access patterns, or pattern recognition rather than a plain contiguous loop.

## Test/build signals
Source metrics: 13 line(s), 275 byte(s), 2 visible loop(s), and 1 top-level function definition(s). Build mode markers: compile. Harness markers: 3 total `dg-*` line(s), 0 dump-scan assertion(s), and 0 effective-target requirement(s). Compile-time signal: success is primarily determined by whether GCC accepts the source and emits the expected vectorizer dump evidence.
