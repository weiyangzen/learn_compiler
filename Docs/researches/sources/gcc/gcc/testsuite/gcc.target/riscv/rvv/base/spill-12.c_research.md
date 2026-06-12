# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/spill-12.c

## Purpose
Forces RVV register spills and reloads in `spill-12.c` so the backend prologue/epilogue and stack slot strategy can be validated with testsuite assembly checks.

## Important APIs/Data Structures
- Key RVV intrinsics used here include `__riscv_save_0`, `__riscv_restore_0`.
- Named functions defined or exposed by the file are `stack_save_restore_1`.
- The central data structures are the RVV vector typedefs and scalar parameters named in the file; they encode element width, LMUL, and signedness directly in the type system.

## Control Flow
Control flow is intentionally flat: one or more small helper functions perform a single RVV intrinsic sequence and then return or store the result, leaving pass/fail to compile acceptance or DejaGnu post-processing.

## Dependencies
- The file is mostly self-contained apart from the GCC testsuite harness and the RVV intrinsic headers it includes.

## Integration Points
- Integrates with the GCC RISC-V RVV testsuite as a single translation unit whose success is determined by compile acceptance.

## Risks
- Spill coverage intentionally depends on register pressure and unscheduled code shape, so allocator improvements can require expectation updates even when semantics stay correct.

## Test/Build Signals
- Uses directive `dg-do compile `.
- Uses directive `dg-options "-march=rv32gcv -mabi=ilp32 -msave-restore -fno-schedule-insns -fno-schedule-insns2 -O3" `.
