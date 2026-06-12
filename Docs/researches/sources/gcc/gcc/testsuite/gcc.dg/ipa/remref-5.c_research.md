# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/remref-5.c

## Purpose
This testcase is compiled to probe GCC behavior around `remref-5.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `static double global = 0.0;`
- top-level declaration `double foo_temp5;`
- top-level declaration `double last_value;`

## Control Flow
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- The executed path uses GCC builtins `__builtin_exp`, tying the behavior to GCC-specific lowering.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O3 -fno-early-inlining -fdump-ipa-cp-details -fdump-tree-optimized" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-final { scan-ipa-dump "Removed a reference" "cp" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-ipa-dump "replaced it with LOAD" "cp" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "builtin_exp" 1 "optimized" } }` adds target gating, final scan checks, or required features.

## Integration Points
- IPA dump checks connect the testcase directly to GCC interprocedural passes and their emitted diagnostics.
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O3 -fno-early-inlining -fdump-ipa-cp-details -fdump-tree-optimized" }`.
- Final scan expectations: `scan-ipa-dump` matches `Removed a reference` in `cp`; `scan-ipa-dump` matches `replaced it with LOAD` in `cp`; `scan-tree-dump-times` matches `builtin_exp`.
