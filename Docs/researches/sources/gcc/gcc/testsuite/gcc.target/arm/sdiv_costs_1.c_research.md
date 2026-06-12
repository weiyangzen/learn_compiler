# Research: sources/gcc/gcc/testsuite/gcc.target/arm/sdiv_costs_1.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "Both sdiv and udiv can be used here, so prefer udiv." and targets `sdiv_costs_1.c`. The observable success condition is mostly in post-build scans of assembler or compiler dumps rather than program output.

## Important APIs/Data Structures
- Primary file-local entry points are `f1`, `f2`, `f3`, `f5`, `f4`, `f6`; these are the functions the testsuite drives through compilation, assembly, or execution.
- DejaGnu directives like `/* { dg-final { scan-assembler-times "udiv\tr\[0-9\]+, r\[0-9\]+, r\[0-9\]+" 4 } } */`, `/* { dg-final { scan-assembler-times "sdiv\tr\[0-9\]+, r\[0-9\]+, r\[0-9\]+" 2 } } */` are part of the contract because they encode the exact assembler or dump artifacts GCC must emit.

## Control Flow
- The file is mostly straight-line scaffolding across `f1`, `f2`, `f3`, `f5`, `f4`, `f6`; each function exists to expose one backend decision point with minimal noise.

## Dependencies
- Target gating and build options come from directives like `/* { dg-options "-O3" } */`, `/* { dg-require-effective-target arm_arch_v8a_ok } */`, `/* { dg-add-options arm_arch_v8a } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Its tightest integration point is the ARM backend output stage, where the harness scans assembler, function bodies, or compiler dumps for the expected pattern.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic spelling changes, register-allocation differences, or pass reordering can break the test without changing semantics.
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-options "-O3" } */`, `/* { dg-require-effective-target arm_arch_v8a_ok } */`, `/* { dg-add-options arm_arch_v8a } */`.
- Final success conditions include `/* { dg-final { scan-assembler-times "udiv\tr\[0-9\]+, r\[0-9\]+, r\[0-9\]+" 4 } } */`, `/* { dg-final { scan-assembler-times "sdiv\tr\[0-9\]+, r\[0-9\]+, r\[0-9\]+" 2 } } */`.
