# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-iround-0.c

## Purpose
This file validates integer rounding conversion from `float` to `int` for `__builtin_iroundf`. It ensures the fixed-length vector form lowers through RVV conversion instructions under fast-math assumptions.

## Important APIs/Data Structures
The source uses `DEF_OP_V_CVT` from `def.h` with source `float`, destination `int`, and builtin `__builtin_iroundf`. Ten widths, from 1 through 512, are instantiated.

## Control Flow
There is no source-level executable flow beyond macro expansion. The test compiles with optimized-dump generation and then checks for exactly nine `vfcvt.x.f.v` matches, no `csrr`, and absence of the duplicated width strings in the optimized dump.

## Dependencies
The visible dependencies are `def.h`, DejaGnu compile/dump scanning, and the RV64 vector target from the `dg-options` line. The conversion-based lowering is the backend behavior the file is trying to keep stable.

## Integration Points
This case integrates float builtin lowering for `iroundf`, fixed-length vector conversion creation, and RVV FP-to-int code generation. It broadens the math subset's rounding-mode coverage beyond floor, ceil, and rint.

## Risks
Like the neighboring float-to-int conversion tests, the exact count indicates current vectorization heuristics rather than pure source cardinality. A small backend behavior change could therefore force a test update without indicating a semantic bug.

## Test/Build Signals
Passing output is compile-only and requires zero `csrr`, zero forbidden width strings in the optimized dump, and exactly nine `vfcvt.x.f.v` matches.
