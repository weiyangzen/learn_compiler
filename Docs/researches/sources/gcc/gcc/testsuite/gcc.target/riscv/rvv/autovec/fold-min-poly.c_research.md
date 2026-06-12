# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/fold-min-poly.c

## Purpose
Compile-only test that checks GCC can fold short constant-trip loops to immediate `vsetivli` setup without reading VL dynamically.

## Important APIs/Data Structures
- Functions defined here: void foo1 (int* restrict a, int* restrict b, int n); void foo2 (int* restrict a, int* restrict b, int n); void foo3 (int* restrict a, int* restrict b, int n)

## Control Flow
- The core execution path is dominated by 3 `for` loop(s), which is what GCC’s RVV vectorizer is expected to recognize.

## Dependencies
- DejaGnu directives define the execution mode and target contract: dg-do compile ; dg-options " -march=rv64gcv_zvl128b -mabi=lp64d -O3 -mrvv-vector-bits=scalable -mrvv-max-lmul=m1" 
- Target-specific compiler options bake in RVV feature expectations via:  -march=rv64gcv_zvl128b -mabi=lp64d -O3 -mrvv-vector-bits=scalable -mrvv-max-lmul=m1

## Integration Points
- Integration is primarily through the GCC testsuite harness and the RVV vectorizer/codegen pipeline exercised by this file.

## Risks
- The main risk is false confidence from a very focused micro-kernel: it protects one vectorization shape, not the broader RVV pipeline.

## Test/Build Signals
- Harness mode and options: dg-do compile ; dg-options " -march=rv64gcv_zvl128b -mabi=lp64d -O3 -mrvv-vector-bits=scalable -mrvv-max-lmul=m1" 
