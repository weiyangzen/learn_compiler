# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/init-repeat-sequence-1.c

## Purpose
This file is the unsigned 8-bit companion to `init-repeat-sequence-0.c`. It checks that alternating `var0`/`var1` initialization for `uint8_t` vector types is recognized and lowered with the same efficient move strategy as the signed case.

## Important APIs/Data Structures
It uses `DEF_REPEAT` from `def.h` to instantiate `v4uqi` through `v4096uqi`. Every generated helper uses the same alternating two-value sequence and therefore exercises pattern recognition across many vector lengths.

## Control Flow
The source contains no direct executable logic beyond macro invocations. DejaGnu compiles the generated functions under RV64GCV with `zvl4096b`, then verifies `vmv.v.x` appears 11 times and `vmv1r.v` does not appear at all.

## Dependencies
The visible dependencies are `def.h`, the GCC testsuite harness, and the RVV backend selected by `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8`. Macro definitions are not inspected because they are outside the listed source set.

## Integration Points
This test feeds the same fixed-length vector initialization path as the signed byte case, but for unsigned semantics. It therefore helps catch regressions where signedness alters pattern lowering or register-move selection.

## Risks
The exact instruction count makes the test brittle if backend heuristics change for some widths. Because the source is almost entirely repeated macro data, review can miss a width omission or malformed alternating sequence.

## Test/Build Signals
Compile-only validation requires the target options to build successfully, `vmv.v.x` to match 11 times, and `vmv1r.v` to stay absent. Those checks are the only direct evidence this file produces.
