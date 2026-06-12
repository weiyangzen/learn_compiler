# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vfsqrt-rv32gcv.c

## Purpose
Compile-only coverage for RVV lowering of vectorized sqrt loops emitted from `vfsqrt-template.h`.

## Important APIs/Data Structures
The file pulls in template-generated kernels and, for the RV32/RV64 Zvfh variants, adds an explicit `TEST_TYPE(_Float16, f16)` instantiation so half-precision codegen is covered too.

## Control Flow
There is no runtime path here. DejaGnu compiles the included kernels with the target-specific march/mabi tuple and then checks that the generated assembly contains the expected count of `vfsqrt.v` instructions.

## Dependencies
Headers/includes: `vfsqrt-template.h`. Key test options: `-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math`.

## Integration Points
Integration is almost entirely through include composition: this file is a thin target wrapper around the shared template plus architecture flags that enable the relevant RVV and Zvfh features.

## Risks
Because the test only scans assembly counts, it can miss semantic regressions that still happen to emit the same mnemonic. It is also sensitive to backend reshaping that changes instruction count without breaking correctness.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math`. Scan/build signals: scan-assembler-times {\tvfsqrt\.v} 3
