# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-floor-1.c

## Purpose
This file is the `floor` companion to `math-ceil-1.c`. It checks that vectorized `floor` for `_Float16`, `float`, and `double` is lowered through RVV conversion instructions under `-ffast-math`.

## Important APIs/Data Structures
The macro surface is `DEF_OP_V` from `def.h` with `__builtin_floorf16`, `__builtin_floorf`, and `__builtin_floor`. Width coverage mirrors the `ceil` test: 12 half-precision cases, 11 single-precision cases, and 10 double-precision cases.

## Control Flow
The file itself contains no explicit algorithmic code. DejaGnu compiles it with optimized tree dumping enabled and then checks for 30 `vfcvt.x.f.v` matches, 30 `vfcvt.f.x.v` matches, no `csrr`, and absence of the listed duplicated-width strings in the optimized dump.

## Dependencies
Visible dependencies are `def.h`, the GCC testsuite harness, the RV64 vector target options with `zvfh`, and `-ffast-math`. These options are essential because they allow the compiler to use the conversion-based lowering pattern this test expects.

## Integration Points
This case integrates with builtin recognition for `floor`, fixed-length vectorization, and RVV conversion instruction selection. It provides the symmetric lowering check that pairs with the `ceil` file in the same directory subset.

## Risks
Asserting exact counts for two opcode families is brittle if the backend changes the synthesis strategy for any subset of widths. The negative dump-text assertions also expose the test to nonsemantic formatting changes in optimization dumps.

## Test/Build Signals
Success means compile-only completion with no `csrr`, no forbidden width strings in the optimized dump, and exactly 30 occurrences each of `vfcvt.x.f.v` and `vfcvt.f.x.v` guarded by `v0.t`.
