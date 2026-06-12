# Research: sources/gcc/gcc/testsuite/gcc.dg/loop-invariant.c

## Purpose
This testcase is compiled to probe GCC behavior around `loop-invariant.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- The file exposes only the minimal declarations needed to trigger the targeted compiler behavior.

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile { target i?86-*-* x86_64-*-* } }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fdump-rtl-loop2_invariant" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-final { scan-rtl-dump "Decided to move invariant" "loop2_invariant" } }` adds target gating, final scan checks, or required features.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/loop-invariant-2.c`.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile { target i?86-*-* x86_64-*-* } }`.
- Build configuration signal: `{ dg-options "-O2 -fdump-rtl-loop2_invariant" }`.
- Final scan expectations: `scan-rtl-dump` matches `Decided to move invariant` in `loop2_invariant`.
