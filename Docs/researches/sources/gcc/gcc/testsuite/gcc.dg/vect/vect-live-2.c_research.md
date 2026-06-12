# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-live-2.c

## Purpose
Checks vectorization when scalar statements or inductions remain live after the loop body.

## Important APIs/data structures
Visible top-level functions are `__attribute__`, `main`. Important supporting interfaces include pragmas `GCC novector`; attributes `noinline`; headers `tree-vect.h`.

## Control flow
The visible control-flow skeleton contains 3 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 2 `if` branch(es), 1 `return` site(s). A `main`-style harness seeds inputs, calls `check_vect()`, executes the kernel under test, and validates results with scalar checks that abort on mismatch.

## Dependencies
Direct source dependencies are `tree-vect.h`. Effective-target gating requires `vect_long`, `vect_shift`, which means the testcase is intentionally tied to vectorizer capabilities available only on certain targets or configurations. The file also injects optimization or vectorizer options through 2 inline `dg-add-options`/`dg-additional-options` directive(s).

## Integration points
No explicit `dg-do` appears, so the testcase relies on the standard `gcc.dg` harness defaults for this source file. Harness directives seen here include `dg-additional-options`, `dg-require-effective-target`, `dg-final`. 2 dump-scan assertion(s) tie the source to specific vectorizer or optimizer diagnostics, making the file part of GCC’s regression contract rather than just a semantic test. `check_vect()` integrates the source with `tree-vect.h` runtime gating so unsupported targets can skip execution cleanly. The present pragmas locally shape optimization expectations, typically by forcing scalar reference loops or suppressing vectorization in validation code.

## Risks
The biggest maintenance risk is brittleness in dump-text matching: benign pass-manager, naming, or diagnostics changes can break the test even when generated code remains acceptable. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures.

## Test/build signals
Source metrics: 61 line(s), 1284 byte(s), 3 visible loop(s), and 2 top-level function definition(s). Build mode markers are implicit; the actionable signals come from the inline harness directives and any self-checking entrypoint. Harness markers: 6 total `dg-*` line(s), 2 dump-scan assertion(s), and 2 effective-target requirement(s). Runtime signal: the file contains executable validation logic that can fail with `abort`/`__builtin_abort` if vectorized execution changes results.
