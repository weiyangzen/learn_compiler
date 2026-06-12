# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/ctz-1.c

## Purpose
This compile-only wrapper checks RVV lowering of the shared count-zero template and expects direct use of `vctz.v` across the integer type family.

## Important APIs/Data Structures
It includes the corresponding template header `ctz-template.h`, which defines the `vclz_<TYPE>` or `vctz_<TYPE>` functions. The local substance is the target-option set adding `riscv_v` and `riscv_zvbb` plus the final assembler count.

## Control Flow
All executable control flow comes from the included template’s single loop per type. This wrapper only fixes the backend feature set and the expected instruction pattern.

## Dependencies
Its direct dependency is `ctz-template.h`. It also depends on the target not using the reduced `riscv_abi_e` ABI and on `zvbb` support for the zero-count instruction.

## Integration Points
This file is the compile-time partner of the corresponding runtime harness and shares one header-defined function family with it.

## Risks
The check is exact about opcode choice, so any backend fallback sequence would fail the test even if it preserved semantics. Because the template covers narrow and wide integers together, one regression can affect the whole matrix.

## Test/Build Signals
The key compile signals are `dg-do compile { target { ! riscv_abi_e`, `riscv_v`, `riscv_zvbb`, `-std=c99 -fno-vect-cost-model`, `assembler vctz.v x8`.
