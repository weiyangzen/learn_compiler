# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/pure-const-2.c

## Purpose
This testcase is compiled to probe GCC behavior around `pure-const-2.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- function `__attribute__((noinline, noclone)) int i_am_pure(char *c, int n)`
- top-level declaration `char array[11];`
- GCC attribute usage `__attribute__((noinline, noclone))`

## Control Flow
- Primary flow centers on `__attribute__`, while the remaining declarations exist mainly to constrain optimization or diagnostics.
- `for` loops are present, providing the iteration pattern that loop optimizers such as unswitching, versioning, LICM, or IV analysis are expected to inspect.
- The executed path uses GCC builtins `__builtin_alloca`, `__builtin_unreachable`, tying the behavior to GCC-specific lowering.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O3 -fdump-tree-local-pure-const1 -fdump-tree-optimized" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-final { scan-tree-dump "found to be pure: i_am_pure" "local-pure-const1"} }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-not "i_am_pure" "optimized"} }` adds target gating, final scan checks, or required features.

## Integration Points
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O3 -fdump-tree-local-pure-const1 -fdump-tree-optimized" }`.
- Final scan expectations: `scan-tree-dump` matches `found to be pure: i_am_pure` in `local-pure-const1`; `scan-tree-dump-not` matches `i_am_pure` in `optimized`.
