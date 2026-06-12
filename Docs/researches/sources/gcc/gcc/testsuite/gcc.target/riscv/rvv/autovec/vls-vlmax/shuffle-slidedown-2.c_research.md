# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-slidedown-2.c

## Purpose
This compile-only RVV autovectorization test drives vlmax shuffle permutations that should lower to `vslidedown` rather than `vslideup` or `vrgather`. The leading `MASK` fragment swaps that relationship, taking the early slice from the shifted upper base and the later slice from the lower base.

## Important APIs/Data Structures
- Preprocessor mask builders such as `MASK`, `MASK4_4`, `MASK4_8`, `MASK4_16`, `MASK4_32`, `MASK4_64`, `MASK4_128`, `MASK8_8` generate lane-selection formulas.
- The file delegates permutation enumeration to `shuffle-slidedown-perm.h`.
- External `SERIES_*`, `TEST_*`, and `PERMUTE*` helpers are consumed through the include chain rather than defined locally.

## Control Flow
Compilation is entirely macro-driven: local `MASK*` macros encode lane placement, the included permutation header instantiates many test cases, and DejaGnu checks the final assembly for the expected slide-down instruction mix.

## Dependencies
- Includes "shuffle-slidedown-perm.h".
- Relies on RV32/RV64 `-march=*gcv`, `-mrvv-max-lmul=m8`, and `-Wno-overflow` options supplied by the test directives.
- Depends on GCC testsuite harness support for `scan-assembler-times` and `scan-assembler-not`.

## Integration Points
This file plugs into the GCC RISC-V RVV autovec testsuite and specifically exercises shuffle recognition at the point where `shuffle_merge_patterns` and slide-pattern selection interact. The in-file comment notes that `vmerge` still appears because merge matching runs before the dedicated slide matcher.

## Risks
- Assembler count checks are brittle against backend reshaping, instruction scheduling changes, or pattern fusion/splitting.
- Most semantics are hidden behind external shuffle macros, so failures can be hard to localize from this file alone.
- Macro expansion volume is high, which can amplify compile-time or diagnostics noise.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-O3 -march=rv64gcv -mrvv-max-lmul=m8 -Wno-overflow" { target { rv64 } } } */`
- `/* { dg-options "-O3 -march=rv32gcv -mrvv-max-lmul=m8 -Wno-overflow" { target { rv32 } } } */`
- `/* { dg-final { scan-assembler-times "vslidedown" 477 } } */`
- `/* { dg-final { scan-assembler-times "vmerge" 164 } } */`
- `/* { dg-final { scan-assembler-not "vslideup" } } */`
- `/* { dg-final { scan-assembler-not "vrgather" } } */`
