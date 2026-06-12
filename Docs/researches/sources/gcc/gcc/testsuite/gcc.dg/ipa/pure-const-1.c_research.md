# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/pure-const-1.c

## Purpose
This testcase is compiled to probe GCC behavior around `pure-const-1.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `int error_code;`
- top-level declaration `static int val;`
- GCC attribute usage `__attribute__((noinline))`
- GCC attribute usage `__attribute__((noinline, noclone))`

## Control Flow
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-do compile { target { nonpic || pie_enabled } } }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O3 -fno-ipa-vrp -fdump-tree-local-pure-const1 -fdump-ipa-pure-const -fdump-tree-optimized -fno-early-inlining -fgnu89-inline" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-final { scan-tree-dump-times "i_am_pure1 .5" 1 "optimized"} }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "i_am_const2 .5" 1 "optimized"} }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "i_am_const3 .5" 1 "optimized"} }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump-times "i_am_pure4 .5" 1 "optimized"} }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump "found to be looping pure: i_am_pure1" "local-pure-const1"} }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-tree-dump "found to be looping pure: i_am_pure4" "local-pure-const1"} }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-ipa-dump "found to be const: i_am_const2" "pure-const"} }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-ipa-dump "found to be const: i_am_const3" "pure-const"} }` adds target gating, final scan checks, or required features.

## Integration Points
- IPA dump checks connect the testcase directly to GCC interprocedural passes and their emitted diagnostics.
- Tree dump checks integrate the file with a specific middle-end pass and its dump naming conventions.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile { target { nonpic || pie_enabled } } }`.
- Build configuration signal: `{ dg-options "-O3 -fno-ipa-vrp -fdump-tree-local-pure-const1 -fdump-ipa-pure-const -fdump-tree-optimized -fno-early-inlining -fgnu89-inline" }`.
- Final scan expectations: `scan-tree-dump-times` matches `i_am_pure1 .5`; `scan-tree-dump-times` matches `i_am_const2 .5`; `scan-tree-dump-times` matches `i_am_const3 .5`; `scan-tree-dump-times` matches `i_am_pure4 .5`; `scan-tree-dump` matches `found to be looping pure: i_am_pure1` in `local-pure-const1`; `scan-tree-dump` matches `found to be looping pure: i_am_pure4` in `local-pure-const1`; `scan-ipa-dump` matches `found to be const: i_am_const2` in `pure-const`; `scan-ipa-dump` matches `found to be const: i_am_const3` in `pure-const`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
