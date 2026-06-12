# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/conversions/vfwcvt-itof-rv32gcv.c

## Purpose
Compile-only RVV conversion test that instantiates conversion kernels or a direct conversion loop and checks that GCC lowers the loop to the expected RISC-V vector conversion instructions.

## Important APIs/Data Structures
- Listed-source includes tie this file to sibling test assets: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/conversions/vfwcvt-itof-template.h

## Control Flow
- Control flow is intentionally simple: a straight loop body is used so the test isolates a single vectorization or code-generation decision.

## Dependencies
- DejaGnu directives define the execution mode and target contract: dg-do compile ; dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable" 
- Target-specific compiler options bake in RVV feature expectations via: -std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable

## Integration Points
- This source integrates with sibling test assets by textual inclusion: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/conversions/vfwcvt-itof-template.h

## Risks
- The main risk is false confidence from a very focused micro-kernel: it protects one vectorization shape, not the broader RVV pipeline.

## Test/Build Signals
- Harness mode and options: dg-do compile ; dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable" 
