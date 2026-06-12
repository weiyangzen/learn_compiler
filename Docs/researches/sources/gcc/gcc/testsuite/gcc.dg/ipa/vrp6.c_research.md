# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/vrp6.c

## Purpose
This testcase is compiled to probe GCC behavior around `vrp6.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- function `__attribute__((noinline, noclone)) int foo (int *p)`
- top-level declaration `struct st s2;`
- top-level declaration `int a;`
- GCC attribute usage `__attribute__((noinline, noclone))`

## Control Flow
- Primary flow centers on `__attribute__`, while the remaining declarations exist mainly to constrain optimization or diagnostics.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fdump-ipa-cp-details -fdump-tree-vrp1" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-final { scan-ipa-dump "Setting value range.* \\\[1, \\+INF\\\]" "cp" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "if" 1 "vrp1" } }` adds target gating, final scan checks, or required features.

## Integration Points
- IPA dump checks connect the testcase directly to GCC interprocedural passes and their emitted diagnostics.
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -fdump-ipa-cp-details -fdump-tree-vrp1" }`.
- Final scan expectations: `scan-ipa-dump` matches `Setting value range.* \\\[1, \\+INF\\\]` in `cp`; `scan-tree-dump-times` matches `if`.
