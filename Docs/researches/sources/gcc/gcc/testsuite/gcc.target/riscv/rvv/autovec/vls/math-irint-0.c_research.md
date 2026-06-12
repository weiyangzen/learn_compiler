# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-irint-0.c

## Purpose
This file validates vectorized integer rounding-to-nearest conversion from `float` to `int` through `__builtin_irintf`. It checks the fixed-length RVV lowering path rather than scalar fallback behavior.

## Important APIs/Data Structures
The file uses `DEF_OP_V_CVT` with source type `float`, destination type `int`, and builtin `__builtin_irintf`. Ten widths are instantiated through macro expansion.

## Control Flow
The file body contains no direct runtime flow. The test compiles with `-ffast-math -fdump-tree-optimized`, then scans for `vfcvt.x.f.v` exactly nine times, rejects `csrr`, and rejects the repeated width strings listed in the `dg-final` clauses.

## Dependencies
Visible dependencies are `def.h`, DejaGnu scan support, and the RV64GCV backend enabled by `-march=rv64gcv_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8`. The fast-math flag is part of the effective contract because it affects builtin lowering latitude.

## Integration Points
This test integrates builtin recognition for `irintf`, vector conversion expansion, and RVV FP-to-int instruction selection. It provides coverage for a rounding-mode-sensitive path that differs semantically from `ifloorf` and `iceilf`.

## Risks
The count-based assertion is exposed to heuristic drift because one of the ten instantiated widths is evidently not represented by the final conversion count. The dump-text checks introduce another maintenance surface unrelated to output semantics.

## Test/Build Signals
Passing signals are a successful compile, zero `csrr`, zero forbidden width-string matches in the optimized dump, and exactly nine `vfcvt.x.f.v` matches in assembly.
