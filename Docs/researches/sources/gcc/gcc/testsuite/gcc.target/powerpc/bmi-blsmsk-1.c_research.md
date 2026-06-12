# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bmi-blsmsk-1.c

## Purpose
This runnable test validates GCC’s PowerPC implementation of x86 BMI intrinsics by comparing each intrinsic result against a software reference.

## Important APIs/Data Structures
- Defined entry points: `bmi_test`, `calc_blsmsk_u64`.
- Key builtins/intrinsics: `__blsmsk_u64`.
- Data layout notes: State is minimal and mostly carried through local scalars and wrapper parameters.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 1 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `x86intrin.h`, `bmi-check.h`. Target gating is expressed through `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target ppc_cpu_supports_hw } */`. Compilation settings come from `/* { dg-options "-O3 -fno-inline" } */`.

## Integration Points
Shared local helpers are pulled in through `bmi-check.h`. The file integrates with the shared BMI harness by exporting `bmi_test()` in a runnable configuration. Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The BMI/BMI2 files depend on PowerPC support for x86 compatibility intrinsics plus effective-target gating that matches the lowering path in practice.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-O3 -fno-inline" } */`
- Target gates: `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target ppc_cpu_supports_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
