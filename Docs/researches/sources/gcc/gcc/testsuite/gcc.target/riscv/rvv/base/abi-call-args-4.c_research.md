# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-args-4.c

## Purpose
This compile-only test checks ABI handling for large RVV return values and argument permutations, including a tuple-return identity case.

## Important APIs/Data Structures
The key operations are `__riscv_vwadd_vv_i16m2`, `__riscv_vwsub_vv_i32m4`, `__riscv_vwmul_vv_i64m8`, `__riscv_vand_vv_i64m8`. Functions `foo1` through `foo4` widen and combine smaller vector arguments into a `vint64m8_t` return value, while `foo5` returns a `vint8m1x8_t` tuple and relies on `vmv1r.v` register-to-register moves.

## Control Flow
Each of `foo1`..`foo4` performs the same widening-add, widening-subtract, multiply, and bitwise-and pipeline, but with the RVV arguments presented in different orders. `foo5` simply returns the tuple parameter so the assembler pattern can focus on return-register transfer rather than arithmetic.

## Dependencies
The file depends on `riscv_vector.h` and DejaGnu body checks for `vwadd.vv`, `vwsub.vv`, `vwmul.vv`, `vand.vv`, and `vmv1r.v` patterns.

## Integration Points
It covers both incoming argument placement and outgoing large-vector return placement, especially the convention that the final returned `vint64m8_t`/tuple group is rooted in the expected vector register bank.

## Risks
A regression can preserve arithmetic correctness but still return the value in the wrong grouped registers, corrupt tuple lane ordering, or mis-handle argument permutation when wide groups are present.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv_zvfh -mabi=lp64 -O1"  post-compile checks: check-function-bodies "**" ""
