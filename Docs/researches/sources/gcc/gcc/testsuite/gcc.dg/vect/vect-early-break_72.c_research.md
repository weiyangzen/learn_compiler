# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_72.c

## Purpose
Exercises vectorizer handling for loops that can terminate early through returns, breaks, traps, or data-dependent exits.

## Important APIs/data structures
Visible top-level functions are `__attribute__`, `main`. File-scope fixtures or buffers include `ints`, `NUMS32`, `NUMS16`, `longs`, `longlongs`. Important supporting interfaces include compiler builtins `__builtin_ctz`; pragmas `GCC novector`; attributes `noinline`; headers `limits.h`, `assert.h`, `tree-vect.h`.

## Control flow
The visible control-flow skeleton contains 2 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 2 `if` branch(es), 1 explicit `break` exit(s), 1 `return` site(s). A `main`-style harness seeds inputs, calls `check_vect()`, executes the kernel under test, and validates results with scalar checks that abort on mismatch.

## Dependencies
Direct source dependencies are `limits.h`, `assert.h`, `tree-vect.h`. Effective-target gating requires `vect_early_break_hw`, `vect_int`, which means the testcase is intentionally tied to vectorizer capabilities available only on certain targets or configurations. The file also injects optimization or vectorizer options through 1 inline `dg-add-options`/`dg-additional-options` directive(s). Builtin use means the frontend and middle end must preserve specific GCC intrinsic semantics while transforming the loop.

## Integration points
No explicit `dg-do` appears, so the testcase relies on the standard `gcc.dg` harness defaults for this source file. Harness directives seen here include `dg-add-options`, `dg-require-effective-target`, `dg-final`. 1 dump-scan assertion(s) tie the source to specific vectorizer or optimizer diagnostics, making the file part of GCC’s regression contract rather than just a semantic test. `check_vect()` integrates the source with `tree-vect.h` runtime gating so unsupported targets can skip execution cleanly. The present pragmas locally shape optimization expectations, typically by forcing scalar reference loops or suppressing vectorization in validation code.

## Risks
The biggest maintenance risk is brittleness in dump-text matching: benign pass-manager, naming, or diagnostics changes can break the test even when generated code remains acceptable. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. This filename family is especially exposed to legality regressions because it stresses non-trivial vector control flow, predication, access patterns, or pattern recognition rather than a plain contiguous loop.

## Test/build signals
Source metrics: 151 line(s), 2868 byte(s), 2 visible loop(s), and 2 top-level function definition(s). Build mode markers are implicit; the actionable signals come from the inline harness directives and any self-checking entrypoint. Harness markers: 4 total `dg-*` line(s), 1 dump-scan assertion(s), and 2 effective-target requirement(s). Runtime signal: the file contains executable validation logic that can fail with `abort`/`__builtin_abort` if vectorized execution changes results.
