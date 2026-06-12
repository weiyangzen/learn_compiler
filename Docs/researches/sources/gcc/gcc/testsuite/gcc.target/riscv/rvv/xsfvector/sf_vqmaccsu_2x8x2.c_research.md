# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xsfvector/sf_vqmaccsu_2x8x2.c

## Purpose
This file tests SiFive `sf.vqmaccsu.2x8x2` vector multiply-accumulate intrinsics for the 2x8x2 geometry with signed/unsigned mixed-operand accumulate (`su`). It enumerates destination LMULs and policy variants so GCC can be checked against the expected vendor opcode family over a representative type matrix.

## Important APIs/Data Structures
The important APIs are the intrinsic families declared in `riscv_vector.h`, especially __riscv_sf_vqmaccsu_2x8x2, __riscv_sf_vqmaccsu_2x8x2_i32m1, __riscv_sf_vqmaccsu_2x8x2_i32m1_tu, __riscv_sf_vqmaccsu_2x8x2_i32m2, __riscv_sf_vqmaccsu_2x8x2_i32m2_tu, __riscv_sf_vqmaccsu_2x8x2_i32m4, __riscv_sf_vqmaccsu_2x8x2_i32m4_tu, __riscv_sf_vqmaccsu_2x8x2_i32m8, __riscv_sf_vqmaccsu_2x8x2_i32m8_tu, __riscv_sf_vqmaccsu_2x8x2_tu. The test uses RVV signed and/or unsigned 8-bit source vectors feeding 32-bit accumulator vectors, with mask-less and tail-undisturbed forms depending on the specific wrapper.

## Control Flow
Each wrapper simply forwards its vector arguments and `vl` to one intrinsic. The real validation logic lives in the surrounding `check-function-bodies` regex comments, which specify the exact `vsetivli` configuration and expected `sf.vqmacc...` instruction for each type combination.

## Dependencies
The file depends on `riscv_vector.h`, on `-march=rv64gcv_xsfvqmaccdod` to enable the corresponding SiFive extension, and on DejaGNU function-body matching. The source/destination type combinations also depend on correct RVV LMUL relationships so the widened accumulate forms type-check.

## Integration Points
Integration is between vendor intrinsic prototypes, RVV type checking, and the backend pattern that selects the specific `sf.vqmacc*` opcode. Mixed signedness variants especially verify that the frontend API carries enough type information for the correct backend mnemonic to be chosen.

## Risks
The tests are broad but still textual: they can miss numeric semantic issues if the backend emits the expected mnemonic with the wrong internal interpretation. Mixed-signedness variants are also prone to copy/paste regressions because only a small part of the intrinsic name changes while the operand types change substantially.

## Test/Build Signals
The file is a compile-only test for `rv64gcv_xsfvqmaccdod` at `-O3` and ends with `check-function-bodies`. Success means each wrapper-specific regex block matches the emitted `vsetivli` plus `sf.vqmaccsu.2x8x2` assembly sequence.

