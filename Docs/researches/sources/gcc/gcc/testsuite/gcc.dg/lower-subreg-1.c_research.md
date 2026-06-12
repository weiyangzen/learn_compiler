# Research: sources/gcc/gcc/testsuite/gcc.dg/lower-subreg-1.c

## Purpose
This testcase is compiled to probe GCC behavior around `lower-subreg-1.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- The file exposes only the minimal declarations needed to trigger the targeted compiler behavior.

## Control Flow
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile { target { ! { mips64 || { aarch64*-*-* arm*-*-* i?86-*-* ia64-*-* pru-*-* sparc*-*-* x86_64-*-* } } } } }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O -fdump-rtl-subreg1" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-require-effective-target ilp32 }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-rtl-dump "Splitting reg" "subreg1" } }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile { target { ! { mips64 || { aarch64*-*-* arm*-*-* i?86-*-* ia64-*-* pru-*-* sparc*-*-* x86_64-*-* } } } } }`.
- Build configuration signal: `{ dg-options "-O -fdump-rtl-subreg1" }`.
- Final scan expectations: `scan-rtl-dump` matches `Splitting reg` in `subreg1`.
