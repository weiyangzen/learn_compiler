# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-live-6.c

## Purpose
Checks vectorization when scalar statements or inductions remain live after the loop body.

## Important APIs/data structures
Visible top-level functions are `fn1`, `main`. File-scope fixtures or buffers include `a`, `b`. Important supporting interfaces include headers `tree-vect.h`.

## Control flow
The visible control-flow skeleton contains 2 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 1 `if` branch(es), 2 `return` site(s). A `main`-style harness seeds inputs, calls `check_vect()`, executes the kernel under test, and validates results with scalar checks that abort on mismatch.

## Dependencies
Direct source dependencies are `tree-vect.h`.

## Integration points
No explicit `dg-do` appears, so the testcase relies on the standard `gcc.dg` harness defaults for this source file. Harness directives seen here include `dg-final`. 1 dump-scan assertion(s) tie the source to specific vectorizer or optimizer diagnostics, making the file part of GCC’s regression contract rather than just a semantic test. `check_vect()` integrates the source with `tree-vect.h` runtime gating so unsupported targets can skip execution cleanly.

## Risks
The biggest maintenance risk is brittleness in dump-text matching: benign pass-manager, naming, or diagnostics changes can break the test even when generated code remains acceptable.

## Test/build signals
Source metrics: 31 line(s), 494 byte(s), 2 visible loop(s), and 2 top-level function definition(s). Build mode markers are implicit; the actionable signals come from the inline harness directives and any self-checking entrypoint. Harness markers: 1 total `dg-*` line(s), 1 dump-scan assertion(s), and 0 effective-target requirement(s). Runtime signal: the file contains executable validation logic that can fail with `abort`/`__builtin_abort` if vectorized execution changes results.
