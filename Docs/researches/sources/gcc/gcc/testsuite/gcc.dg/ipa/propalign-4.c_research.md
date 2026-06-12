# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/propalign-4.c

## Purpose
This testcase is compiled to probe GCC behavior around `propalign-4.c`. The code is intentionally shaped to feed an interprocedural analysis pass and then confirm the resulting IPA dump or optimized tree state. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `int n;`
- GCC attribute usage `__attribute__((aligned(16))`
- GCC attribute usage `__attribute__((noinline))`

## Control Flow
- The executed path uses GCC builtins `__builtin_memset`, tying the behavior to GCC-specific lowering.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O2 -fdump-ipa-cp" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-skip-if "No alignment restrictions" { { ! natural_alignment_32 } && { ! natural_alignment_64 } } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-ipa-dump "align: 8, misalign: 4" "cp" } }` adds target gating, final scan checks, or required features.

## Integration Points
- IPA dump checks connect the testcase directly to GCC interprocedural passes and their emitted diagnostics.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O2 -fdump-ipa-cp" }`.
- Final scan expectations: `scan-ipa-dump` matches `align: 8, misalign: 4` in `cp`.
