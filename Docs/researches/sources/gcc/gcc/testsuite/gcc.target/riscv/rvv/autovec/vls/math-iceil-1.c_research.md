# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-iceil-1.c

## Purpose
This file tests integer ceiling conversion from `double` to `int` on fixed-length vectors. The goal is to validate the double-precision lowering path and, specifically, the RVV narrowing conversion instruction it uses.

## Important APIs/Data Structures
The file uses `DEF_OP_V_CVT` with source `double`, destination `int`, and builtin `__builtin_iceil`. It instantiates ten widths, from 1 through 512 elements, via macro-generated helper functions.

## Control Flow
No direct function bodies appear in the file. The DejaGnu flow is compile-only with optimized dump generation, followed by assembler and dump scans that require `vfncvt.x.f.w` exactly nine times, reject `csrr`, and reject the duplicated-width strings that appear elsewhere in this math subset.

## Dependencies
Visible dependencies are `def.h`, DejaGnu, and RV64 vector options `-march=rv64gcv_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -ffast-math -fdump-tree-optimized`. The narrowing-conversion opcode check makes double-to-int lowering the central dependency.

## Integration Points
This file integrates builtin recognition for `iceil`, fixed-length vectorization of double lanes, and RVV narrowing FP-to-int conversion selection. It pairs directly with the float version to distinguish single- and double-precision lowering behavior.

## Risks
The exact `vfncvt.x.f.w` count is brittle if one more width starts vectorizing or if the backend changes the conversion recipe. Because only the final count is checked, the file gives limited detail about which width caused a regression.

## Test/Build Signals
The test passes on a successful compile, no `csrr`, no forbidden width strings in the optimized dump, and exactly nine `vfncvt.x.f.w` matches in the generated assembly.
