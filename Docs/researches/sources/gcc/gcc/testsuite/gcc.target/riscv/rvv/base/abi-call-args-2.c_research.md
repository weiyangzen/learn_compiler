# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-args-2.c

## Purpose
This compile-only varargs test checks that RVV arguments to an untyped variadic list are not delivered through vector argument registers.

## Important APIs/Data Structures
The important structures are `va_list`, `va_start`, `va_arg`, and `va_end`, together with RVV intrinsics such as `__riscv_vmv_v_x_i8m1`, `__riscv_vredsum_vs_i8m1_i8m1`, and `__riscv_vmv_x_s_i8m1_i8`. The callee consumes `vint8m1_t` values from the varargs stream and reduces them to an `int8_t` sum.

## Control Flow
The function seeds an all-zero vector accumulator, iterates `count` times through the variadic argument list, reduces each `vint8m1_t` argument into the accumulator, then extracts and returns the final scalar lane. The absence of vector stores in the assembly is the ABI assertion.

## Dependencies
This file depends on `stdarg.h`, `riscv_vector.h`, and DejaGnu compile checks that explicitly forbid `vs*r`, `vsm`, and `vse*` patterns in the call setup path.

## Integration Points
It covers the boundary between RVV typed arguments and the generic varargs ABI, where GCC must spill or marshal values in a way that `va_arg` can recover without vector-register calling semantics.

## Risks
If vector varargs accidentally stay in vector registers, `va_arg` will read the wrong memory image. A subtler risk is silently inserting vector stores in the prologue and depending on a layout that the generic varargs ABI never promised.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv_zvfh -mabi=lp64 -O1" 
