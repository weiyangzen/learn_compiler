# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/propbits-2.c

## Purpose
This testcase is compiled to probe GCC behavior around `propbits-2.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `extern int a;`
- top-level declaration `extern int b;`
- GCC attribute usage `__attribute__((noinline))`

## Control Flow
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fno-early-inlining -fdump-ipa-cp -fdump-tree-optimized" }`, which enables the pass, dump stream, or target mode under test.
- External functions `fail_test`, `pass_test` must resolve from the runtime or companion translation units.
- External objects `a`, `b` are supplied outside this file and shape linkage assumptions.
- Harness directive `{ dg-final { scan-ipa-dump "Adjusting mask for param 0 to 0xf" "cp" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-not "fail_test" "optimized" } }` adds target gating, final scan checks, or required features.

## Integration Points
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.
- IPA dump checks connect the testcase directly to GCC interprocedural passes and their emitted diagnostics.
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -fno-early-inlining -fdump-ipa-cp -fdump-tree-optimized" }`.
- Final scan expectations: `scan-ipa-dump` matches `Adjusting mask for param 0 to 0xf` in `cp`; `scan-tree-dump-not` matches `fail_test` in `optimized`.
