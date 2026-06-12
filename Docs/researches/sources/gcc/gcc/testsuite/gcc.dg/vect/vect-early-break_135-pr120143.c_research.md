# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_135-pr120143.c

## Purpose
Exercises vectorizer handling for loops that can terminate early through returns, breaks, traps, or data-dependent exits. The filename ties the testcase to historical GCC PR coverage for `pr120143`.

## Important APIs/data structures
Visible top-level functions are `c`, `main`. File-scope fixtures or buffers include `a`, `g`, `v`, `x`.

## Control flow
The visible control-flow skeleton contains 3 `for` loop(s) and 0 `while` loop(s). A `main`-style entrypoint drives the testcase directly rather than relying only on compile-time dump checks.

## Dependencies
The source is largely self-contained and depends mainly on GCC builtins plus the testsuite harness semantics expressed in comments. The file also injects optimization or vectorizer options through 2 inline `dg-add-options`/`dg-additional-options` directive(s).

## Integration points
Explicit DejaGnu action: `compile`. Harness directives seen here include `dg-do`, `dg-add-options`, `dg-additional-options`.

## Risks
The main risk is semantic drift in the reduced reproducer: a future cleanup can accidentally change the narrow loop shape that currently exercises the intended vectorizer corner case. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. This filename family is especially exposed to legality regressions because it stresses non-trivial vector control flow, predication, access patterns, or pattern recognition rather than a plain contiguous loop.

## Test/build signals
Source metrics: 18 line(s), 400 byte(s), 3 visible loop(s), and 2 top-level function definition(s). Build mode markers: compile. Harness markers: 3 total `dg-*` line(s), 0 dump-scan assertion(s), and 0 effective-target requirement(s). Runtime signal: the file contains executable validation logic that can fail with `abort`/`__builtin_abort` if vectorized execution changes results.
