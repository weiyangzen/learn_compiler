# Research: sources/gcc/gcc/testsuite/gcc.target/arm/pr88648-asm-syntax-unified.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "Test for unified syntax assembly generation." and targets `pr88648-asm-syntax-unified.c`. It serves as a reduced regression test for GCC bug `pr88648` on ARM. The observable success condition is mostly in post-build scans of assembler or compiler dumps rather than program output.

## Important APIs/Data Structures
- Primary file-local entry points are `test`; these are the functions the testsuite drives through compilation, assembly, or execution.
- DejaGnu directives like `/* { dg-final { scan-assembler-times {\.syntax\sunified} 3 } } */`, `/* { dg-final { scan-assembler-not {\.syntax\sdivided} } } */` are part of the contract because they encode the exact assembler or dump artifacts GCC must emit.

## Control Flow
- The file is mostly straight-line scaffolding across `test`; each function exists to expose one backend decision point with minimal noise.

## Dependencies
- Target gating and build options come from directives like `/* { dg-require-effective-target arm_arch_v7a_ok } */`, `/* { dg-options "-marm -masm-syntax-unified" } */`, `/* { dg-add-options arm_arch_v7a } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Its tightest integration point is the ARM backend output stage, where the harness scans assembler, function bodies, or compiler dumps for the expected pattern.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic spelling changes, register-allocation differences, or pass reordering can break the test without changing semantics.
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-require-effective-target arm_arch_v7a_ok } */`, `/* { dg-options "-marm -masm-syntax-unified" } */`, `/* { dg-add-options arm_arch_v7a } */`.
- Final success conditions include `/* { dg-final { scan-assembler-times {\.syntax\sunified} 3 } } */`, `/* { dg-final { scan-assembler-not {\.syntax\sdivided} } } */`.
