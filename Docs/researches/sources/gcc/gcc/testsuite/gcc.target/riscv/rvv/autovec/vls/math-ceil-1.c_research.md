# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-ceil-1.c

## Purpose
This file validates vectorized `ceil` semantics for `_Float16`, `float`, and `double` under `-ffast-math`. The key expectation is that GCC lowers these operations through RVV floating-point-to-integer and integer-to-floating-point conversion sequences rather than scalar library calls.

## Important APIs/Data Structures
The file uses `DEF_OP_V` from `def.h` with `__builtin_ceilf16`, `__builtin_ceilf`, and `__builtin_ceil`. It instantiates 12 half-precision widths, 11 single-precision widths, and 10 double-precision widths, covering a broad cross-section of fixed-length vectors.

## Control Flow
There is no direct runtime logic in the file body. The test flow is compile-only with `-ffast-math -fdump-tree-optimized`, followed by checks that `vfcvt.x.f.v` appears 30 times, `vfcvt.f.x.v` appears 30 times, `csrr` does not appear, and multiple duplicated-width strings are absent from the optimized dump.

## Dependencies
Visible dependencies are `def.h`, DejaGnu, the RV64GCV target with `zvfh`, and the middle-end transformations enabled by `-ffast-math`. The conversion-opcode checks imply dependence on a specific builtins-to-RVV lowering path.

## Integration Points
This file integrates floating-point builtins, fast-math simplification, vectorized conversion expansion, and final RVV instruction selection. It is one of the few listed tests that clearly spans both builtin recognition and backend conversion codegen.

## Risks
The file is especially brittle because it asserts exact counts for two different conversion opcodes while also depending on fast-math assumptions. Any change in how `ceil` is synthesized, or in how many widths vectorize, can change the count without changing user-visible correctness.

## Test/Build Signals
Passing output requires a clean compile, no `csrr`, no forbidden width strings in the optimized dump, and exactly 30 matches each for `vfcvt.x.f.v` and `vfcvt.f.x.v` using mask `v0.t`.
