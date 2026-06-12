# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect_noseg-4.c

## Purpose
This compile-only wrapper reruns the corresponding struct-vectorization source with `-mno-autovec-segment`. Its role is to prove that RVV segment load/store instructions are not emitted when segment autovectorization is disabled.

## Important APIs/Data Structures
No new data structures or loop bodies are introduced here. The file delegates all executable logic to the included source and adds negative assembly expectations as its local contract.

## Control Flow
All control flow lives in the included compile source. This wrapper only changes the lowering policy and the final assembly expectations.

## Dependencies
Its direct local dependency is `struct_vect-4.c`. The wrapper depends on the backend honoring `-mno-autovec-segment` across the full included test body.

## Integration Points
It is the compile-time fallback branch paired with a segmented compile test and a no-segment runtime test. Together they cover both codegen and semantic preservation.

## Risks
Negative opcode checks can fail after backend refactors even when generated code is still correct. The fixed-length variants also intentionally check absence of `vsetvli`, which makes them especially precise.

## Test/Build Signals
The file’s value is in signals such as `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -funroll-all-loops -fno-schedule-insns -fno-schedule-insns2 -mno-autovec-segment`, `assembler-not v[ls]seg[2-8]e[123468]+.v`, `assembler-not vsetvli`.
