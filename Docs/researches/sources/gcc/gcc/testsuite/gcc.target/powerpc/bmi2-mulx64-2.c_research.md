# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bmi2-mulx64-2.c

## Purpose
This runnable test validates GCC’s PowerPC implementation of x86 BMI2 intrinsics against a software reference.

## Important APIs/Data Structures
- Defined entry points: `calc_mul_u64`, `calc_mulx_u64`, `bmi2_test`.
- Key builtins/intrinsics: `_mulx_u64`.
- Data layout notes: 128-bit scalar or vector forms are part of the coverage surface.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 2 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `x86intrin.h`, `bmi2-check.h`. Target gating is expressed through `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target ppc_cpu_supports_hw } */`. Compilation settings come from `/* { dg-options "-O3" } */`.

## Integration Points
Shared local helpers are pulled in through `bmi2-check.h`. The file integrates with the shared BMI2 harness by exporting `bmi2_test()` in a runnable configuration. Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions. The BMI/BMI2 files depend on PowerPC support for x86 compatibility intrinsics plus effective-target gating that matches the lowering path in practice.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-O3" } */`
- Target gates: `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target ppc_cpu_supports_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
