# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bmi2-mulx32-1.c

## Purpose
This runnable test validates GCC’s PowerPC implementation of x86 BMI2 intrinsics against a software reference.

## Important APIs/Data Structures
- Defined entry points: `calc_mul_u32`, `gen_mulx`, `bmi2_test`.
- Key builtins/intrinsics: None in this file.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 2 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `bmi2-check.h`. Target gating is expressed through `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target ppc_cpu_supports_hw } */`. Compilation settings come from `/* { dg-options "-O3" } */`.

## Integration Points
Shared local helpers are pulled in through `bmi2-check.h`. The file integrates with the shared BMI2 harness by exporting `bmi2_test()` in a runnable configuration. Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-O3" } */`
- Target gates: `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target ppc_cpu_supports_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
