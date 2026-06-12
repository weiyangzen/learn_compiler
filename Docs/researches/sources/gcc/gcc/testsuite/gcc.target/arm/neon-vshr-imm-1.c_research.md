# Research: sources/gcc/gcc/testsuite/gcc.target/arm/neon-vshr-imm-1.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "Verify that VSHR immediate is used." and targets `neon-vshr-imm-1.c`. It focuses on NEON intrinsic lowering or runtime correctness for the operation named in the file. The observable success condition is mostly in post-build scans of assembler or compiler dumps rather than program output.

## Important APIs/Data Structures
- Primary file-local entry points are `f1`; these are the functions the testsuite drives through compilation, assembly, or execution.
- DejaGnu directives like `/* { dg-final { scan-assembler "vshr\.s32.*#3" } } */` are part of the contract because they encode the exact assembler or dump artifacts GCC must emit.

## Control Flow
- Loops are fixed-trip or data-parallel, intentionally written so the optimizer can fold them into a target instruction pattern rather than preserve scalar iteration.

## Dependencies
- Target gating and build options come from directives like `/* { dg-require-effective-target arm_neon_ok } */`, `/* { dg-options "-O2 -ftree-vectorize" } */`, `/* { dg-add-options arm_neon } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Its tightest integration point is the ARM backend output stage, where the harness scans assembler, function bodies, or compiler dumps for the expected pattern.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic spelling changes, register-allocation differences, or pass reordering can break the test without changing semantics.
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.
- Intrinsic and vector tests are exposed to feature-matrix drift, header changes, and alternate but valid instruction-selection choices on nearby architectures.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-require-effective-target arm_neon_ok } */`, `/* { dg-options "-O2 -ftree-vectorize" } */`, `/* { dg-add-options arm_neon } */`.
- Final success conditions include `/* { dg-final { scan-assembler "vshr\.s32.*#3" } } */`.
