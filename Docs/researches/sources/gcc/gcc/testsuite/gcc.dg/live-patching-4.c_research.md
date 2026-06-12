# Research: sources/gcc/gcc/testsuite/gcc.dg/live-patching-4.c

## Purpose
This testcase is compiled to probe GCC behavior around `live-patching-4.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `extern int sum, n, m;`
- GCC attribute usage `__attribute__((always_inline))`

## Control Flow
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -flive-patching=inline-only-static -fdump-tree-einline-optimized" }`, which enables the pass, dump stream, or target mode under test.
- External functions `__attribute__` must resolve from the runtime or companion translation units.
- External objects `m` are supplied outside this file and shape linkage assumptions.
- Harness directive `{ dg-final { scan-tree-dump "Inlining foo/1 into main/3" "einline" } }` adds target gating, final scan checks, or required features.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -flive-patching=inline-only-static -fdump-tree-einline-optimized" }`.
- Final scan expectations: `scan-tree-dump` matches `Inlining foo/1 into main/3` in `einline`.
