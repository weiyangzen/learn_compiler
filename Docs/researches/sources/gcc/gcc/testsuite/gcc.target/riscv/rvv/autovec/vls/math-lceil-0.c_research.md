# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-lceil-0.c

## Purpose
This file validates vectorized ceiling conversion from `double` to `long`. It checks whether `__builtin_lceil` over fixed-length vectors lowers to RVV conversion instructions rather than scalar expansion.

## Important APIs/Data Structures
The source uses `DEF_OP_V_CVT` from `def.h` with source type `double`, destination type `long`, and builtin `__builtin_lceil`. It instantiates ten widths from 1 to 512 elements.

## Control Flow
There is no handwritten function logic in the file. The harness compiles with `-ffast-math -fdump-tree-optimized`, then scans for `vfcvt.x.f.v` exactly nine times, rejects `csrr`, and rejects the duplicated-width strings listed in the final checks.

## Dependencies
Visible dependencies are `def.h`, DejaGnu compile/dump support, and the RV64GCV target with `zvfh` in the `dg-options`. The file depends on a specific double-to-long vector conversion lowering path.

## Integration Points
This test integrates double-precision builtin recognition, integer conversion vectorization, and RVV FP-to-integer code generation for `long` results. It extends the math subset beyond `int` destinations and therefore broadens ABI-sensitive coverage.

## Risks
Because `long` is ABI-dependent, this file is more tightly coupled to the selected `lp64d` environment than the `int` destination tests. The exact conversion count is still heuristic-sensitive, and the tree-dump string checks add another nonsemantic failure mode.

## Test/Build Signals
The file passes when it compiles successfully under the RV64 LP64D target, emits no `csrr`, omits the forbidden width strings from the optimized dump, and emits `vfcvt.x.f.v` exactly nine times.
