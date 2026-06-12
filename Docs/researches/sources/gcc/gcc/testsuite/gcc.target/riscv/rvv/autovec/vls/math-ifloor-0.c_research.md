# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-ifloor-0.c

## Purpose
This file validates vectorized integer floor conversion from `float` to `int`. It checks whether `__builtin_ifloorf` is lowered to RVV conversion instructions over fixed-length vectors instead of scalarized code paths.

## Important APIs/Data Structures
The file uses `DEF_OP_V_CVT` from `def.h` with source `float`, destination `int`, and builtin `__builtin_ifloorf`. Ten width variants are instantiated, from 1 through 512.

## Control Flow
There is no handwritten logic in the source. The test compiles with `-ffast-math -fdump-tree-optimized`, then checks for nine `vfcvt.x.f.v` matches, no `csrr`, and absence of duplicated width strings in the optimized dump.

## Dependencies
The visible dependencies are `def.h`, DejaGnu's dump and scan support, and the RV64GCV vector target configured without `zvfh`. The file depends on the compiler choosing a conversion-based lowering for `ifloorf`.

## Integration Points
This case integrates builtin lowering for `ifloorf`, vector conversion generation, and RVV FP-to-int codegen. It complements the `iceilf` and `irintf` files by checking a different rounding direction but the same source and destination domains.

## Risks
The mismatch between ten macro instantiations and nine expected conversions means the test is tied to current vectorization heuristics for one width. As with adjacent math tests, dump-text checks can break from internal formatting changes rather than semantic regressions.

## Test/Build Signals
A passing run is compile-only and requires no `csrr`, no forbidden width strings in the optimized dump, and exactly nine `vfcvt.x.f.v` matches in assembly.
