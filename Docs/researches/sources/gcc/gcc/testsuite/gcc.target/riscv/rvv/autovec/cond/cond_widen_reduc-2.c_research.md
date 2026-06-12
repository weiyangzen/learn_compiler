# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_widen_reduc-2.c

## Purpose
Compile-only GCC testsuite case that checks whether a conditional loop pattern in this source is autovectorized into the intended RVV instruction sequence for RISC-V.

## Important APIs/Data Structures
- Listed-source includes tie this file to sibling test assets: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_widen_reduc-1.c

## Control Flow
- Control flow is intentionally simple: a straight loop body is used so the test isolates a single vectorization or code-generation decision.

## Dependencies
- DejaGnu directives define the execution mode and target contract: dg-do compile ; dg-additional-options "-march=rv64gcv_zvfh_zvl128b -mabi=lp64d -mrvv-vector-bits=scalable -mrvv-max-lmul=m2 -fno-vect-cost-model -ffast-math" 
- Target-specific compiler options bake in RVV feature expectations via: -march=rv64gcv_zvfh_zvl128b -mabi=lp64d -mrvv-vector-bits=scalable -mrvv-max-lmul=m2 -fno-vect-cost-model -ffast-math
- `-ffast-math` relaxes floating-point semantics so fused or predicated vector forms are legal, which is central to several FMA and reduction checks.

## Integration Points
- This source integrates with sibling test assets by textual inclusion: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_widen_reduc-1.c

## Risks
- Floating-point flags intentionally weaken IEEE guarantees; that helps trigger RVV idioms but can mask issues that would appear under stricter FP modes.

## Test/Build Signals
- Harness mode and options: dg-do compile ; dg-additional-options "-march=rv64gcv_zvfh_zvl128b -mabi=lp64d -mrvv-vector-bits=scalable -mrvv-max-lmul=m2 -fno-vect-cost-model -ffast-math" 
