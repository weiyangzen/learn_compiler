# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-ifloor-1.c

## Purpose
This file tests integer floor conversion from `double` to `int` in the fixed-length RVV autovectorization pipeline. It verifies that the double-precision case uses the narrowing conversion instruction expected by the backend.

## Important APIs/Data Structures
The file relies on `DEF_OP_V_CVT` from `def.h` with source `double`, destination `int`, and builtin `__builtin_ifloor`. It instantiates widths 1 through 512, yielding ten generated test cases.

## Control Flow
The source has no explicit control flow. DejaGnu compiles it with fast-math and optimized-dump generation, then requires nine `vfncvt.x.f.w` matches, no `csrr`, and no duplicated-width strings in the optimized tree dump.

## Dependencies
Visible dependencies are `def.h`, the GCC testsuite harness, and the RV64 vector target specified by the file's `dg-options`. Because only listed files may be used, the macro-expanded helper details remain inferred.

## Integration Points
This test integrates double-precision builtin lowering, vector conversion generation, and RVV narrowing FP-to-int instruction selection for the floor rounding mode. It forms the double companion to `math-ifloor-0.c`.

## Risks
The file assumes a stable narrowing-conversion strategy and a stable vectorization set. If GCC starts vectorizing an additional width or synthesizes `ifloor` differently, the exact count can shift and force test maintenance.

## Test/Build Signals
Success is compile-only and requires no `csrr`, no forbidden width strings in the optimized dump, and exactly nine assembler matches for `vfncvt.x.f.w`.
