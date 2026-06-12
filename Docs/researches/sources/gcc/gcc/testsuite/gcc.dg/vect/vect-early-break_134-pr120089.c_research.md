# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_134-pr120089.c

## Purpose
Exercises vectorizer handling for loops that can terminate early through returns, breaks, traps, or data-dependent exits. The filename ties the testcase to historical GCC PR coverage for `pr120089`.

## Important APIs/data structures
Visible top-level functions are `__attribute__`, `main`. Named data-shape declarations include `type`, `Vec2`. Important supporting interfaces include compiler builtins `__builtin_abort`, `__builtin_memcpy`, `__builtin_trap`; attributes `noipa`; headers `tree-vect.h`.

## Control flow
The visible control-flow skeleton contains 2 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 6 `if` branch(es), 2 `return` site(s). A `main`-style harness seeds inputs, calls `check_vect()`, executes the kernel under test, and validates results with scalar checks that abort on mismatch.

## Dependencies
Direct source dependencies are `tree-vect.h`. The file also injects optimization or vectorizer options through 2 inline `dg-add-options`/`dg-additional-options` directive(s). Builtin use means the frontend and middle end must preserve specific GCC intrinsic semantics while transforming the loop.

## Integration points
No explicit `dg-do` appears, so the testcase relies on the standard `gcc.dg` harness defaults for this source file. Harness directives seen here include `dg-add-options`, `dg-additional-options`. `check_vect()` integrates the source with `tree-vect.h` runtime gating so unsupported targets can skip execution cleanly.

## Risks
The main risk is semantic drift in the reduced reproducer: a future cleanup can accidentally change the narrow loop shape that currently exercises the intended vectorizer corner case. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. This filename family is especially exposed to legality regressions because it stresses non-trivial vector control flow, predication, access patterns, or pattern recognition rather than a plain contiguous loop.

## Test/build signals
Source metrics: 66 line(s), 1578 byte(s), 2 visible loop(s), and 2 top-level function definition(s). Build mode markers are implicit; the actionable signals come from the inline harness directives and any self-checking entrypoint. Harness markers: 2 total `dg-*` line(s), 0 dump-scan assertion(s), and 0 effective-target requirement(s). Runtime signal: the file contains executable validation logic that can fail with `abort`/`__builtin_abort` if vectorized execution changes results.
