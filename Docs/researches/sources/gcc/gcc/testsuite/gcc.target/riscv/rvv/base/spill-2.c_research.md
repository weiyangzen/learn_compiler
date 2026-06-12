# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/spill-2.c

## Purpose
Forces RVV register spills and reloads in `spill-2.c` so the backend prologue/epilogue and stack slot strategy can be validated with testsuite assembly checks.

## Important APIs/Data Structures
- Important vector/data types include `vint16mf4_t`, `vint16mf2_t`, `vint16m1_t`, `vint16m2_t`, `vint16m4_t`, `vint16m8_t`, `vuint16mf4_t`, `vuint16mf2_t`, with further variants referenced in the file.
- Named functions defined or exposed by the file are `spill_2`, `spill_3`, `spill_4`, `spill_5`, `spill_6`, `spill_7`, `spill_9`, `spill_10`, `spill_11`, `spill_12`, plus additional helpers.
- The central data structures are the RVV vector typedefs and scalar parameters named in the file; they encode element width, LMUL, and signedness directly in the type system.

## Control Flow
Control flow is intentionally flat: one or more small helper functions perform a single RVV intrinsic sequence and then return or store the result, leaving pass/fail to compile acceptance or DejaGnu post-processing.

## Dependencies
- Includes listed local helper `riscv_vector.h`, so the testcase integrates with another in-scope source artifact.
- Includes `macro.h` as a required compile-time dependency for RVV types, helper macros, or libc declarations.

## Integration Points
- Depends on the public RVV intrinsic API surface in `riscv_vector.h`, tying frontend builtin typing to backend lowering.

## Risks
- Aggressive pointer casts are useful for minimization but depend on backend assumptions about aliasing and object representation.
- Spill coverage intentionally depends on register pressure and unscheduled code shape, so allocator improvements can require expectation updates even when semantics stay correct.

## Test/Build Signals
- Uses directive `dg-do compile `.
- Uses directive `dg-options "-march=rv32gc_zve64d -mabi=ilp32 -mpreferred-stack-boundary=3 -O3 -fno-schedule-insns -fno-schedule-insns2" `.
