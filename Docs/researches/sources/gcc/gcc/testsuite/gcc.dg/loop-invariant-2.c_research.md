# Research: sources/gcc/gcc/testsuite/gcc.dg/loop-invariant-2.c

## Purpose
This testcase is compiled to probe GCC behavior around `loop-invariant-2.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `volatile int x;`

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- The executed path uses GCC builtins `__builtin_expect`, tying the behavior to GCC-specific lowering.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fdump-rtl-loop2_invariant" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-final { scan-rtl-dump "Don't move invariant from bb: .*out of loop" "loop2_invariant" } }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -fdump-rtl-loop2_invariant" }`.
- Final scan expectations: `scan-rtl-dump` matches `Don't move invariant from bb: .*out of loop` in `loop2_invariant`.
