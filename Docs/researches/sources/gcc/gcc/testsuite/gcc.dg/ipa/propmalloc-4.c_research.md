# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/propmalloc-4.c

## Purpose
This testcase is compiled to probe GCC behavior around `propmalloc-4.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- The file exposes only the minimal declarations needed to trigger the targeted compiler behavior.

## Control Flow
- The executed path uses GCC builtins `__builtin_malloc`, tying the behavior to GCC-specific lowering.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fdump-tree-local-pure-const-details -fdelete-null-pointer-checks" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-skip-if "" keeps_null_pointer_checks }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump "Function found to be malloc: foo" "local-pure-const1" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-not "Function found to be malloc: foo2" "local-pure-const1" } }` adds target gating, final scan checks, or required features.

## Integration Points
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -fdump-tree-local-pure-const-details -fdelete-null-pointer-checks" }`.
- Final scan expectations: `scan-tree-dump` matches `Function found to be malloc: foo` in `local-pure-const1`; `scan-tree-dump-not` matches `Function found to be malloc: foo2` in `local-pure-const1`.
