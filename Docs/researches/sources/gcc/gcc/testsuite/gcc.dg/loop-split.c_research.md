# Research: sources/gcc/gcc/testsuite/gcc.dg/loop-split.c

## Purpose
This testcase runs compiled code from `loop-split.c` to validate the generated behavior at execution time. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- GCC attribute usage `__attribute__((noinline, noclone))`

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- `while` loops contribute CFG shapes that are useful for stressing optimizer reasoning over exits, invariants, or self-modifying alias conditions.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-do run }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fsplit-loops -fdump-tree-lsplit-details" }`, which enables the pass, dump stream, or target mode under test.
- External functions `abort`, `printf` must resolve from the runtime or companion translation units.
- Harness directive `{ dg-require-effective-target int32plus }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "Loop split" 16 "lsplit" } }` adds target gating, final scan checks, or required features.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do run }`.
- Build configuration signal: `{ dg-options "-O2 -fsplit-loops -fdump-tree-lsplit-details" }`.
- Final scan expectations: `scan-tree-dump-times` matches `Loop split`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
