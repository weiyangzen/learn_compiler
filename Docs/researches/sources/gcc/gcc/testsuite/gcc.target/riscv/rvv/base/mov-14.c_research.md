# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-14.c

## Purpose
Half-precision RVV move regression that specifically targets the `zvfhmin` extension. It checks that `_Float16` vector objects are copied with `vle16`/`vse16` or whole-register `vl?re16`/`vs?r` instructions just like other 16-bit element types.

## Important APIs and Data Structures
The file defines `typedef _Float16 float16_t` and uses RVV float16 vector typedefs from `riscv_vector.h`, including `vfloat16mf4_t` through `vfloat16m8_t`. DejaGNU body regexes and `check-function-bodies` supply the verification contract.

## Control Flow
Each helper function is a straight-line load and store of one half-precision RVV object. Fractional LMUL cases require `vsetvli` plus element loads/stores, while LMUL 1, 2, 4, and 8 expect the whole-register transfer family.

## Dependencies
Dependencies are `-march=rv32gcv_zvfhmin -mabi=ilp32d -O3`, `_Float16` support, `riscv_vector.h`, and the testsuite body matcher.

## Integration Points
It integrates with the GCC RISC-V backend path for `zvfhmin`-enabled RVV code generation, ensuring the half-precision type family participates in the same move selection logic as integer and float32 cases.

## Risks
Half-precision support often sits behind separate feature gating, so architecture-flag regressions or alternate move lowering would break this file. The regexes are also strict about using 16-bit move instructions rather than scalarized fallback code.

## Test/Build Signals
The file is compile-only. Success means all six helpers match the expected assembler bodies under `check-function-bodies`.
