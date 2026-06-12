# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/mask_struct_store-1.c

## Purpose
This compile-only file generates the masked segmented-store test matrix for 2 interleaved destination fields. It checks whether GCC lowers masked replicated stores into RVV `vsseg*` operations.

## Important APIs/Data Structures
The macro API is `TEST_LOOP`, `TEST2`, `TEST1`, and `TEST`. Each generated function takes `(dest, src, cond, bias, intptr_t n)`, computes `value = src[i] + bias`, and conditionally writes that value to every field in one interleaved record.

## Control Flow
Each generated function executes one loop over `i`. Inside the loop it computes the biased scalar once, branches on `cond[i]`, and if true writes that value into 2 consecutive field positions beginning at `dest[i * 2]`.

## Dependencies
This source depends on `stdint-gcc.h` and on DejaGNU RVV compile options. It has no local helper includes in the segmented form.

## Integration Points
Its generated function family is included directly by the matching runtime wrapper, and its compile options are mirrored by the no-segment wrapper and the runtime no-segment wrapper.

## Risks
The test is coupled to exact segmented-store opcode selection and to the count of expanded type combinations. It also assumes the compiler preserves the source-level “compute once, replicate many times” structure closely enough for the expected codegen.

## Test/Build Signals
The substantive signals are `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model`, `assembler vsseg2e8.v v[0-9]+,\s*([a-x0-9]+),\s*v0.t x16`, `assembler vsseg2e16.v v[0-9]+,\s*([a-x0-9]+),\s*v0.t x20`, `assembler vsseg2e32.v v[0-9]+,\s*([a-x0-9]+),\s*v0.t x20`, `assembler vsseg2e64.v v[0-9]+,\s*([a-x0-9]+),\s*v0.t x20`.
