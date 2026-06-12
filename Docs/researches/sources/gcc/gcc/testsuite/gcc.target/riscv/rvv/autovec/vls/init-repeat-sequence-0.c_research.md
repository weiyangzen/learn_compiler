# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/init-repeat-sequence-0.c

## Purpose
This file tests repeated alternating scalar initialization for signed 8-bit fixed-length vectors. It stresses whether GCC recognizes a `var0, var1, var0, var1...` pattern and lowers it as efficient broadcast-based RVV construction rather than repeated vector copies.

## Important APIs/Data Structures
The file is entirely built from `DEF_REPEAT` macro calls in `def.h`. It covers `int8_t` vector families from `v4qi` up to `v4096qi`, all populated with alternating `var0` and `var1` operands.

## Control Flow
There is no hand-authored control flow. DejaGnu compiles the generated helpers with `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8`, then checks for `vmv.v.x` exactly 11 times and confirms `vmv1r.v` is never used.

## Dependencies
Visible dependencies are `def.h`, the DejaGnu directive set, and the RVV backend that handles fixed-length vector construction. Since `def.h` is outside the allowed source list, the report treats the macro-generated helper shape as inferred.

## Integration Points
The test integrates with constant/repeat-pattern recognition in the RISC-V vectorizer and instruction selector. The negative `vmv1r.v` assertion shows the test is guarding against a more copy-heavy implementation strategy.

## Risks
This case is sensitive to small backend tuning changes because it hard-codes both positive and negative instruction expectations. Its very large source-level initializer lists also make accidental pattern breakage easy if one alternating element is edited incorrectly.

## Test/Build Signals
The compile-only success criteria are stable RV64 RVV compilation, exactly 11 `vmv.v.x` matches, and zero `vmv1r.v` matches. Those signals imply GCC used scalar-to-vector move construction across the tested 8-bit widths.
