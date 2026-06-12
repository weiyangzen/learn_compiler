# Research: sources/gcc/gcc/testsuite/gcc.dg/ira-loop-pressure.c

## Purpose
This testcase is compiled to probe GCC behavior around `ira-loop-pressure.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `float tt;`

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile { target { { i?86-*-* x86_64-*-* } && lp64 } } }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fira-loop-pressure -fdump-rtl-loop2_invariant " }`, which enables the pass, dump stream, or target mode under test.
- External functions `foo2`, `foo3` must resolve from the runtime or companion translation units.
- Harness directive `{ dg-final { scan-rtl-dump "Decided to move invariant" "loop2_invariant" } }` adds target gating, final scan checks, or required features.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile { target { { i?86-*-* x86_64-*-* } && lp64 } } }`.
- Build configuration signal: `{ dg-options "-O2 -fira-loop-pressure -fdump-rtl-loop2_invariant " }`.
- Final scan expectations: `scan-rtl-dump` matches `Decided to move invariant` in `loop2_invariant`.
