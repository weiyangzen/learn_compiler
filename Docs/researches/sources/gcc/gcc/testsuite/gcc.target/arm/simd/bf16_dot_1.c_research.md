# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/bf16_dot_1.c

## Purpose
This `assemble`-mode GCC ARM testsuite file is anchored by the source comment "BF16 DOT without lane." and targets `bf16_dot_1.c`. It focuses on ARM SIMD/MVE/NEON/BF16/FP16 instruction selection through intrinsics, vector types, or vectorizable loops. The observable success condition is mostly in post-build scans of assembler or compiler dumps rather than program output.

## Important APIs/Data Structures
- Primary file-local entry points are `test_vbfdot_f32`, `test_vbfdotq_f32`, `test_vbfdot_lane_f32_0`, `test_vbfdot_lane_f32_1`, `test_vbfdot_laneq_f32_0`, `test_vbfdot_laneq_f32_1`, `test_vbfdot_laneq_f32_2`, `test_vbfdot_laneq_f32_3`; these are the functions the testsuite drives through compilation, assembly, or execution.
- Important called operations include `vbfdot_f32`, `vbfdotq_f32`, `vbfdot_lane_f32`, `vbfdot_laneq_f32`, `vbfdotq_lane_f32`, `vbfdotq_laneq_f32`; these are usually ARM intrinsics, helper routines, or builtins that force a particular backend path.
- Important data shapes include `float32x2_t`, `bfloat16x4_t`, `float32x4_t`, `bfloat16x8_t`, which are the vector or ABI-sensitive types steering instruction selection.
- Headers `#include "arm_neon.h"` provide the intrinsic declarations, helper definitions, or feature macros the file depends on.
- DejaGnu directives like `/* { dg-final { scan-assembler-times {\tvdot.bf16\td[0-9]+, d[0-9]+, d[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvdot.bf16\tq[0-9]+, q[0-9]+, q[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvdot.bf16\td[0-9]+, d[0-9]+, d[0-9]+\[0\]\n} 3 } } */` are part of the contract because they encode the exact assembler or dump artifacts GCC must emit.

## Control Flow
- The file is mostly straight-line scaffolding across `test_vbfdot_f32`, `test_vbfdotq_f32`, `test_vbfdot_lane_f32_0`, `test_vbfdot_lane_f32_1`, `test_vbfdot_laneq_f32_0`, `test_vbfdot_laneq_f32_1`; each function exists to expose one backend decision point with minimal noise.

## Dependencies
- Header dependencies are `#include "arm_neon.h"`.
- Target gating and build options come from directives like `/* { dg-require-effective-target arm_v8_2a_bf16_neon_ok } */`, `/* { dg-options "-save-temps -O2" } */`, `/* { dg-add-options arm_v8_2a_bf16_neon } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.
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
- Build and gating signals are declared in `/* { dg-require-effective-target arm_v8_2a_bf16_neon_ok } */`, `/* { dg-options "-save-temps -O2" } */`, `/* { dg-add-options arm_v8_2a_bf16_neon } */`.
- Final success conditions include `/* { dg-final { scan-assembler-times {\tvdot.bf16\td[0-9]+, d[0-9]+, d[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvdot.bf16\tq[0-9]+, q[0-9]+, q[0-9]+\n} 1 } } */`, `/* { dg-final { scan-assembler-times {\tvdot.bf16\td[0-9]+, d[0-9]+, d[0-9]+\[0\]\n} 3 } } */`, `/* { dg-final { scan-assembler-times {\tvdot.bf16\td[0-9]+, d[0-9]+, d[0-9]+\[1\]\n} 3 } } */`.
