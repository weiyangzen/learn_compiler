# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vrndnzx_1.c

## Purpose
This file is a focused AArch64 SIMD intrinsic regression test. Test the vrnd[32,64][z,x] intrinsics. It exercises `vrnd32z_f32` and related helpers such as `vrnd32z_f64`, `vrnd32x_f32`, `vrnd32x_f64`.

## Important APIs/Data Structures
Top-level functions: `foo_32z`, `foo_32z_q`, `foo_32z_f64`, `foo_32z_q_f64`, `foo_32x`, `foo_32x_q`, `foo_32x_f64`, `foo_32x_q_f64`. Key intrinsics/built-ins: `vrnd32z_f32`, `vrnd32z_f64`, `vrnd32x_f32`, `vrnd32x_f64`, `vrnd64z_f32`, `vrnd64z_f64`, `vrnd64x_f32`, `vrnd64x_f64`, `vrnd32zq_f32`, `vrnd32zq_f64`. Vector/scalar data types come from `arm_neon.h` and are expressed as ACLE lane, vector, or polynomial types.

## Control Flow
Control flow is wrapper-style and deliberately shallow: each test function forwards its arguments to a single intrinsic or builtin form, leaving DejaGnu assembler matching to validate the backend lowering.

## Dependencies
Headers: `arm_neon.h`. Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`.

## Integration Points
It exercises GCC's lowering for `vrnd32z_f32` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O2 -march=armv8.5-a" }`; `{ dg-final { scan-assembler-times "frint32z\tv\[0-9\]+\.2s, v\[0-9\]+\.2s\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32z\tv\[0-9\]+\.4s, v\[0-9\]+\.4s\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32z\td\[0-9\]+, d\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32z\tv\[0-9\]+\.2d, v\[0-9\]+\.2d\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32x\tv\[0-9\]+\.2s, v\[0-9\]+\.2s\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32x\tv\[0-9\]+\.4s, v\[0-9\]+\.4s\n" 1 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-times "frint32z\tv\[0-9\]+\.2s, v\[0-9\]+\.2s\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32z\tv\[0-9\]+\.4s, v\[0-9\]+\.4s\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32z\td\[0-9\]+, d\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32z\tv\[0-9\]+\.2d, v\[0-9\]+\.2d\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32x\tv\[0-9\]+\.2s, v\[0-9\]+\.2s\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32x\tv\[0-9\]+\.4s, v\[0-9\]+\.4s\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32x\td\[0-9\]+, d\[0-9\]+\n" 1 } }`; `{ dg-final { scan-assembler-times "frint32x\tv\[0-9\]+\.2d, v\[0-9\]+\.2d\n" 1 } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
