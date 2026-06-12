# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/conversions/vfncvt-itof-template.h

## Purpose
Template header that defines a family of noipa conversion kernels used by multiple RISC-V RVV autovectorization compile and run tests in this subset.

## Important APIs/Data Structures
- Macro layer drives most coverage: TEST, TESTS, TEST_ALL
- External dependencies referenced by include: stdint-gcc.h

## Control Flow
- The core execution path is dominated by 2 `for` loop(s), which is what GCC’s RVV vectorizer is expected to recognize.

## Dependencies
- Most kernels depend on GCC’s fixed-width test typedef header `stdint-gcc.h` so the same source can map cleanly onto RV32 and RV64 variants.

## Integration Points
- Half-precision coverage links this file to the RVV `zvfh` feature subset and to frontend support for `_Float16`.

## Risks
- The main risk is false confidence from a very focused micro-kernel: it protects one vectorization shape, not the broader RVV pipeline.

## Test/Build Signals
