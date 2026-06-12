# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-fmax-3.c

## Purpose
Exercises fused multiply-add recognition and correctness when scalar `__builtin_fma` loops are vectorized.

## Important APIs/data structures
Visible top-level functions are `__attribute__`, `main`. Important supporting interfaces include compiler builtins `__builtin_abort`, `__builtin_fmax`; attributes `noipa`; headers `tree-vect.h`.

## Control flow
The visible control-flow skeleton contains 2 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 12 `if` branch(es), 1 `return` site(s). A `main`-style harness seeds inputs, calls `check_vect()`, executes the kernel under test, and validates results with scalar checks that abort on mismatch.

## Dependencies
Direct source dependencies are `tree-vect.h`. Effective-target gating requires `vect_double`, which means the testcase is intentionally tied to vectorizer capabilities available only on certain targets or configurations. Builtin use means the frontend and middle end must preserve specific GCC intrinsic semantics while transforming the loop.

## Integration points
No explicit `dg-do` appears, so the testcase relies on the standard `gcc.dg` harness defaults for this source file. Harness directives seen here include `dg-require-effective-target`, `dg-final`. 2 dump-scan assertion(s) tie the source to specific vectorizer or optimizer diagnostics, making the file part of GCC’s regression contract rather than just a semantic test. `check_vect()` integrates the source with `tree-vect.h` runtime gating so unsupported targets can skip execution cleanly.

## Risks
The biggest maintenance risk is brittleness in dump-text matching: benign pass-manager, naming, or diagnostics changes can break the test even when generated code remains acceptable. Target gates and hand-picked options make behavior sensitive to backend capability changes, option defaults, and cost-model adjustments across architectures. Alignment and aliasing assumptions are part of the test shape, so refactoring declarations or pointer qualifiers could silently change which vector path GCC chooses.

## Test/build signals
Source metrics: 85 line(s), 1911 byte(s), 2 visible loop(s), and 2 top-level function definition(s). Build mode markers are implicit; the actionable signals come from the inline harness directives and any self-checking entrypoint. Harness markers: 3 total `dg-*` line(s), 2 dump-scan assertion(s), and 1 effective-target requirement(s). Runtime signal: the file contains executable validation logic that can fail with `abort`/`__builtin_abort` if vectorized execution changes results.
