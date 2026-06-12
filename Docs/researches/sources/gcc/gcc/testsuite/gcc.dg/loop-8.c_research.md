# Research: sources/gcc/gcc/testsuite/gcc.dg/loop-8.c

## Purpose
This testcase is compiled to probe GCC behavior around `loop-8.c`. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- The file exposes only the minimal declarations needed to trigger the targeted compiler behavior.

## Control Flow
- `while` loops contribute CFG shapes that are useful for stressing optimizer reasoning over exits, invariants, or self-modifying alias conditions.
- After compiling, the harness inspects generated dumps or assembly text to verify that the intended transformation, elimination, or annotation is present.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-O1 -fdump-rtl-loop2_invariant" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-skip-if "unexpected IV" { "hppa*-*-* mips*-*-* visium-*-* powerpc*-*-* riscv*-*-* mmix-*-* vax-*-* loongarch*-*-*" } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-additional-options "-march=zEC12" { target { s390*-*-* } } }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-final { scan-rtl-dump-not "without introducing a new temporary register" "loop2_invariant" } }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- String-based dump or assembly matching is fragile against internal pass renaming, formatting churn, or harmless optimizer refactoring.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-O1 -fdump-rtl-loop2_invariant" }`.
- Final scan expectations: `scan-rtl-dump-not` matches `without introducing a new temporary register` in `loop2_invariant`.
