# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/ternop/ternop-2.c

## Purpose
This compile-only source defines ternary-op variant 2. Its scalar contract is that it chains three accumulations: `dest1 += src1*src2`, then `dest2 += src1*dest1`, then `dest3 += src2*dest2`.

## Important APIs/Data Structures
The file’s local API is the `TEST_TYPE` macro that emits one `ternop_<TYPE>` function per scalar type, plus `TEST_ALL()` to enumerate the tested type family: `TYPE`, `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t`, `int64_t`, `uint64_t`, `_Float16`, `float`, `double`. All functions take restricted destination/source pointers and a runtime trip count `n`.

## Control Flow
Every generated function is a single counted loop. The exact arithmetic inside the loop changes by variant number, but the tests consistently structure the expression so GCC can try to form RVV ternary integer or floating-point operations instead of separate multiply and add/subtract steps.

## Dependencies
The direct dependency is only `stdint-gcc.h`; the rest of the contract lives in DejaGNU compile options such as scalable RVV, ABI selection, and often `-ffast-math`.

## Integration Points
Each compile file feeds a matching runtime wrapper and, for many variants, a matching `ternop_nofm-*` compile wrapper plus `ternop_run_zvfh-*` `_Float16` runtime wrapper. The variant number is the stable join key across those files.

## Risks
These tests are highly codegen-sensitive. Variants with dependent destination updates can force move instructions (`vmv`) and intentionally test that boundary; fused floating-point variants also depend on `-ffast-math` remaining strong enough to permit contraction.

## Test/Build Signals
The decisive compile signals are `dg-do compile`, `-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-schedule-insns -ffast-math -fno-vect-cost-model`, `assembler vmacc.vv x8`, `assembler vfmacc.vv x3`, `assembler-not vmv`.
