# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/abs-run.c

## Purpose
This runtime harness checks the absolute-value template on `int8_t`, `int16_t`, `int32_t`, `int64_t`, `float`, `double`. It validates in-place transformation rather than just opcode selection.

## Important APIs/Data Structures
It includes `abs-template.h`, allocates one fixed-size array per tested type with `SZ = 128`, and uses the macro `RUN`/`RUN_ALL` to execute the same oracle pattern across types.

## Control Flow
For each type, the harness fills the array with alternating non-negative and negative values, calls `vabs_<TYPE>` in place, and then asserts that every element equals the expected absolute value.

## Dependencies
Its local dependency is `abs-template.h`, `assert.h`. The `_Float16`-only harness also depends on `riscv_zvfh`, while the general harness depends only on `riscv_v`.

## Integration Points
This file is the semantic counterpart to the `abs-rv32gcv.c` and `abs-rv64gcv.c` compile checks. Both runtime files share the same template but target different type subsets and hardware feature requirements.

## Risks
The integer oracle uses `__builtin_abs` in the assertion even for `_Float16` and floating types in the source text, so the correctness of implicit conversions matters. The harness is also intentionally in-place, which would expose aliasing mistakes if the template changed.

## Test/Build Signals
The relevant signals are `dg-do run { target { riscv_v`, `-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl -ffast-math`.
