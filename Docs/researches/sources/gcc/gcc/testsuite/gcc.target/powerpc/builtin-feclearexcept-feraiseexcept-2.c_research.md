# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtin-feclearexcept-feraiseexcept-2.c

## Purpose
This runnable test checks semantic correctness of `__builtin_feclearexcept` and `__builtin_feraiseexcept` against the active floating-point environment.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `__builtin_feraiseexcept`, `__builtin_feclearexcept`.
- Data layout notes: Fixed arrays hold input fixtures or expected lane patterns. `FE_*` exception masks and the active floating-point environment are the relevant data model.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 1 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `fenv.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target fenv_exceptions } */`. Compilation settings come from `/* { dg-options "-lm -fno-builtin" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
Floating-point-environment behavior can vary with libc and OS support, so builtin correctness and runtime environment behavior are both part of the risk surface.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-lm -fno-builtin" } */`
- Target gates: `/* { dg-require-effective-target fenv_exceptions } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
