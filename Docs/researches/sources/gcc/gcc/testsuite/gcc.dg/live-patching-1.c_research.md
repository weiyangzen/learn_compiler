# Research: sources/gcc/gcc/testsuite/gcc.dg/live-patching-1.c

## Purpose
This testcase is compiled to probe GCC behavior around `live-patching-1.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `extern int sum, n, m;`

## Control Flow
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -flive-patching=inline-only-static -fdump-ipa-inline" }`, which enables the pass, dump stream, or target mode under test.
- External objects `m` are supplied outside this file and shape linkage assumptions.
- Harness directive `{ dg-final { scan-ipa-dump "foo/1 function has external linkage when the user requests only inlining static for live patching" "inline" } }` adds target gating, final scan checks, or required features.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.
- IPA dump checks connect the testcase directly to GCC interprocedural passes and their emitted diagnostics.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -flive-patching=inline-only-static -fdump-ipa-inline" }`.
- Final scan expectations: `scan-ipa-dump` matches `foo/1 function has external linkage when the user requests only inlining static for live patching` in `inline`.
