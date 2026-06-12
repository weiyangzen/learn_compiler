# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/scalar_move-9.c

## Purpose
Validates scalar-to-vector or vector-to-scalar move lowering in `scalar_move-9.c`, including the exact `vsetvl*` setup and transfer instruction selection.

## Important APIs/Data Structures
- Key RVV intrinsics used here include `__riscv_vmv_s_x_u64m2_tu`.
- Important vector/data types include `vuint64m2_t`, `size_t`.
- Named functions defined or exposed by the file are `f1`, `f2`, `f3`.
- The central data structures are the RVV vector typedefs and scalar parameters named in the file; they encode element width, LMUL, and signedness directly in the type system.

## Control Flow
Control flow is intentionally flat: one or more small helper functions perform a single RVV intrinsic sequence and then return or store the result, leaving pass/fail to compile acceptance or DejaGnu post-processing.

## Dependencies
- Includes listed local helper `riscv_vector.h`, so the testcase integrates with another in-scope source artifact.

## Integration Points
- Integrates directly with backend code generation by matching emitted mnemonics, register usage, or `.option arch` directives.
- Depends on the public RVV intrinsic API surface in `riscv_vector.h`, tying frontend builtin typing to backend lowering.

## Risks
- Assembler regexes make the test sensitive to benign backend spelling, scheduling, or register-allocation changes.

## Test/Build Signals
- Uses directive `dg-do compile `.
- Uses directive `dg-options "-march=rv32gcv -mabi=ilp32d -fno-schedule-insns -fno-schedule-insns2 -O3" `.
