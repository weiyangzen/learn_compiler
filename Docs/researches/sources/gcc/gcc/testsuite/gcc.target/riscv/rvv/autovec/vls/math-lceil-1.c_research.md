# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-lceil-1.c

## Purpose
This file checks vectorized ceiling conversion from `float` to `long` in an RV32 configuration. It is notable because it shifts both ABI and architecture width, making it the only listed file that explicitly tests the 32-bit target side of this conversion family.

## Important APIs/Data Structures
The file uses `DEF_OP_V_CVT` from `def.h` with source `float`, destination `long`, and builtin `__builtin_lceilf`. Ten widths are instantiated, from 1 through 512.

## Control Flow
There is no direct source-level control flow. The DejaGnu harness compiles under `-march=rv32gcv_zvl4096b -mabi=ilp32f -O3 -mrvv-max-lmul=m8 -ffast-math -fdump-tree-optimized`, then checks for nine `vfcvt.x.f.v` matches, no `csrr`, and absence of the duplicated-width strings in the optimized dump.

## Dependencies
Visible dependencies are `def.h`, DejaGnu, and the RV32GCV ILP32F target configuration. This file's meaning depends strongly on the ABI because `long` is 32-bit here, unlike the LP64D case in `math-lceil-0.c`.

## Integration Points
It integrates float builtin lowering for `lceilf`, fixed-length vector conversion generation, and RVV FP-to-integer codegen in a 32-bit ABI environment. That makes it the most ABI-specific file in the listed subset.

## Risks
Because `long` width changes across ABIs, this test is vulnerable to target-misconfiguration mistakes as well as backend lowering changes. The exact scan count of nine also suggests width-selective vectorization, so small heuristic shifts can force maintenance.

## Test/Build Signals
Passing output is compile-only and requires successful RV32 ILP32F compilation, no `csrr`, no forbidden width strings in the optimized dump, and exactly nine `vfcvt.x.f.v` matches in assembly.
