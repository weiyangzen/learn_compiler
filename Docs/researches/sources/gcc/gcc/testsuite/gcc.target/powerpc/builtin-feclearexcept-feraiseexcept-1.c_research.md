# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtin-feclearexcept-feraiseexcept-1.c

## Purpose
This runnable test exercises `__builtin_feclearexcept` and `__builtin_feraiseexcept` across forms that either expand inline or fall back to libc calls, ensuring GCC handles both paths cleanly.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `__builtin_feclearexcept`, `__builtin_feraiseexcept`.
- Data layout notes: `FE_*` exception masks and the active floating-point environment are the relevant data model.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch.

## Dependencies
Headers: `fenv.h`. Target gating is expressed through `/* { dg-require-effective-target fenv_exceptions } */`. Compilation settings come from `/* { dg-options "-lm -fno-builtin" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
Floating-point-environment behavior can vary with libc and OS support, so builtin correctness and runtime environment behavior are both part of the risk surface.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-lm -fno-builtin" } */`
- Target gates: `/* { dg-require-effective-target fenv_exceptions } */`
