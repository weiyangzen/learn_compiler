# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/remref-0.c

## Purpose
This testcase is compiled to probe GCC behavior around `remref-0.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- GCC attribute usage `__attribute__((noinline, noclone, used, noipa))`

## Control Flow
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O3 -fno-early-inlining -fno-ipa-sra -fno-ipa-cp -fdump-ipa-inline -fdump-tree-optimized" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-final { scan-ipa-dump "ipa-prop: Removed a reference" "inline" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-not "hooray" "optimized" } }` adds target gating, final scan checks, or required features.

## Integration Points
- IPA dump checks connect the testcase directly to GCC interprocedural passes and their emitted diagnostics.
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O3 -fno-early-inlining -fno-ipa-sra -fno-ipa-cp -fdump-ipa-inline -fdump-tree-optimized" }`.
- Final scan expectations: `scan-ipa-dump` matches `ipa-prop: Removed a reference` in `inline`; `scan-tree-dump-not` matches `hooray` in `optimized`.
