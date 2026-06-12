# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-neg-zero.c

## Purpose
Covers floating-point negative-zero-sensitive transformations under vectorization.

## Important APIs/data structures
Visible top-level functions are `__attribute__`, `main`. Important supporting interfaces include compiler builtins `__builtin_abort`, `__builtin_signbit`; pragmas `GCC novector`; attributes `always_inline`.

## Control flow
The visible control-flow skeleton contains 4 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 2 `if` branch(es), 1 `return` site(s). A `main`-style entrypoint drives the testcase directly rather than relying only on compile-time dump checks.

## Dependencies
The source is largely self-contained and depends mainly on GCC builtins plus the testsuite harness semantics expressed in comments. The file also injects optimization or vectorizer options through 2 inline `dg-add-options`/`dg-additional-options` directive(s). Builtin use means the frontend and middle end must preserve specific GCC intrinsic semantics while transforming the loop.

## Integration points
No explicit `dg-do` appears, so the testcase relies on the standard `gcc.dg` harness defaults for this source file. Harness directives seen here include `dg-add-options`, `dg-additional-options`. The present pragmas locally shape optimization expectations, typically by forcing scalar reference loops or suppressing vectorization in validation code.

## Risks
The main risk is semantic drift in the reduced reproducer: a future cleanup can accidentally change the narrow loop shape that currently exercises the intended vectorizer corner case. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures.

## Test/build signals
Source metrics: 38 line(s), 799 byte(s), 4 visible loop(s), and 2 top-level function definition(s). Build mode markers are implicit; the actionable signals come from the inline harness directives and any self-checking entrypoint. Harness markers: 2 total `dg-*` line(s), 0 dump-scan assertion(s), and 0 effective-target requirement(s). Runtime signal: the file contains executable validation logic that can fail with `abort`/`__builtin_abort` if vectorized execution changes results.
