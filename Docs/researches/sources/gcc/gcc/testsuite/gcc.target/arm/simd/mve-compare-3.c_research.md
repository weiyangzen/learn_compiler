# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/mve-compare-3.c

## Purpose
This `assemble`-mode GCC ARM testsuite file is anchored by the source comment "float 16 tests." and targets `mve-compare-3.c`. It focuses on ARM SIMD/MVE/NEON/BF16/FP16 instruction selection through intrinsics, vector types, or vectorizable loops. The observable success condition is mostly in post-build scans of assembler or compiler dumps rather than program output.

## Important APIs/Data Structures
- Important called operations include `_reg`, `vector_size`; these are usually ARM intrinsics, helper routines, or builtins that force a particular backend path.
- Important data shapes include `__fp16`, which are the vector or ABI-sensitive types steering instruction selection.
- Preprocessor generators `ELEM_TYPE`, `INT_ELEM_TYPE`, `COMPARE` stamp out test families so one file can cover multiple widths, signedness variants, or operand forms.
- Target-sensitive attributes such as `vector_size(16` are themselves under test because they change code-generation rules, emitted directives, or diagnostics.
- DejaGnu directives like `/* { dg-final { scan-assembler-times {\tvcmp.f16\teq, q[0-9]+, q[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvcmp.f16\tne, q[0-9]+, q[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvcmp.f16\tlt, q[0-9]+, q[0-9]+\n} 1 } } */` are part of the contract because they encode the exact assembler or dump artifacts GCC must emit.

## Control Flow
- Much of the behavior is replicated through macro expansion, so the meaningful control flow is the repeated loop or straight-line expression inside each generated function body.

## Dependencies
- Target gating and build options come from directives like `/* { dg-require-effective-target arm_v8_1m_mve_fp_ok } */`, `/* { dg-add-options arm_v8_1m_mve_fp } */`, `/* { dg-additional-options "-O3 -funsafe-math-optimizations" } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.
- SIMD coverage depends on the appropriate NEON, MVE, BF16, FP16, or hard-float feature switches because the declarations and expected opcodes are target-specific.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Its tightest integration point is the ARM backend output stage, where the harness scans assembler, function bodies, or compiler dumps for the expected pattern.

## Risks
- Assembler and dump regexes are brittle: harmless mnemonic spelling changes, register-allocation differences, or pass reordering can break the test without changing semantics.
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.
- Intrinsic and vector tests are exposed to feature-matrix drift, header changes, and alternate but valid instruction-selection choices on nearby architectures.

## Test/Build Signals
- The harness mode is `dg-do assemble`.
- Build and gating signals are declared in `/* { dg-require-effective-target arm_v8_1m_mve_fp_ok } */`, `/* { dg-add-options arm_v8_1m_mve_fp } */`, `/* { dg-additional-options "-O3 -funsafe-math-optimizations" } */`.
- Final success conditions include `/* { dg-final { scan-assembler-times {\tvcmp.f16\teq, q[0-9]+, q[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvcmp.f16\tne, q[0-9]+, q[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvcmp.f16\tlt, q[0-9]+, q[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvcmp.f16\tle, q[0-9]+, q[0-9]+\n} 1 } } */`.
