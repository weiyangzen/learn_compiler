# Research: sources/gcc/gcc/testsuite/gcc.dg/ira-shrinkwrap-prep-2.c

## Purpose
This testcase is compiled to probe GCC behavior around `ira-shrinkwrap-prep-2.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- function `__attribute__((noinline, noclone)) foo (long a)`
- top-level declaration `static long g;`
- GCC attribute usage `__attribute__((noinline, noclone))`

## Control Flow
- Primary flow centers on `__attribute__`, while the remaining declarations exist mainly to constrain optimization or diagnostics.
- `while` loops contribute CFG shapes that are useful for stressing optimizer reasoning over exits, invariants, or self-modifying alias conditions.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile { target { { { i?86-*-* x86_64-*-* } && lp64 } || { { powerpc*-*-* && lp64 } || { arm_nothumb || { aarch64*-*-* && lp64 } } } } } }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O3 -fdump-rtl-ira -fdump-rtl-pro_and_epilogue -fno-ipa-ra" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-final { scan-rtl-dump "Will split live ranges of parameters" "ira" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-rtl-dump "Split live-range of register" "ira" { xfail { ! { aarch64*-*-* i?86-*-* x86_64-*-* } } } } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-rtl-dump "Performing shrink-wrapping" "pro_and_epilogue" { xfail arm*-*-* powerpc*-*-* } } }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile { target { { { i?86-*-* x86_64-*-* } && lp64 } || { { powerpc*-*-* && lp64 } || { arm_nothumb || { aarch64*-*-* && lp64 } } } } } }`.
- Build configuration signal: `{ dg-options "-O3 -fdump-rtl-ira -fdump-rtl-pro_and_epilogue -fno-ipa-ra" }`.
- Final scan expectations: `scan-rtl-dump` matches `Will split live ranges of parameters` in `ira`; `scan-rtl-dump` matches `Split live-range of register` in `ira`; `scan-rtl-dump` matches `Performing shrink-wrapping` in `pro_and_epilogue`.
