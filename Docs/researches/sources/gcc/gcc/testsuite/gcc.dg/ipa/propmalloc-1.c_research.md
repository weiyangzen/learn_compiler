# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/propmalloc-1.c

## Purpose
This testcase is compiled to probe GCC behavior around `propmalloc-1.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- function `__attribute__((noinline, no_icf, used)) static void *f(__SIZE_TYPE__ n)`
- GCC attribute usage `__attribute__((noinline, no_icf, used))`

## Control Flow
- Primary flow centers on `__attribute__`, while the remaining declarations exist mainly to constrain optimization or diagnostics.
- The executed path uses GCC builtins `__builtin_abort`, `__builtin_malloc`, tying the behavior to GCC-specific lowering.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fdump-ipa-pure-const-details -fdelete-null-pointer-checks" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-skip-if "" keeps_null_pointer_checks }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-ipa-dump "Function f/\[0-9+\]+ found to be malloc" "pure-const" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-ipa-dump "Function bar/\[0-9+\]+ found to be malloc" "pure-const" } }` adds target gating, final scan checks, or required features.

## Integration Points
- IPA dump checks connect the testcase directly to GCC interprocedural passes and their emitted diagnostics.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -fdump-ipa-pure-const-details -fdelete-null-pointer-checks" }`.
- Final scan expectations: `scan-ipa-dump` matches `Function f/\[0-9+\]+ found to be malloc` in `pure-const`; `scan-ipa-dump` matches `Function bar/\[0-9+\]+ found to be malloc` in `pure-const`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
