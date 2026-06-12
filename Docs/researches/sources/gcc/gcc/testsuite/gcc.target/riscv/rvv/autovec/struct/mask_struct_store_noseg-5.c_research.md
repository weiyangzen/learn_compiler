# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/mask_struct_store_noseg-5.c

## Purpose
This compile-only wrapper reruns the 6-field masked store source with `-mno-autovec-segment`. It ensures RVV segment-store instructions are suppressed when segmented autovectorization is disabled.

## Important APIs/Data Structures
It defines no new loop body. Instead it includes the segmented compile source and adds a negative assembler assertion over the same generated type matrix.

## Control Flow
All executable logic comes from the included compile source. This wrapper only changes the backend policy and therefore the expected final assembly.

## Dependencies
Its local dependency is the sibling compile file `mask_struct_store-5.c`. It also depends on the backend not emitting any `vsseg*` pattern under the no-segment option.

## Integration Points
This file joins the segmented compile test, segmented runtime test, and no-segment runtime test to form the complete masked-store validation matrix.

## Risks
As with other negative codegen tests, refactoring in opcode names or fallback lowering can invalidate the test even when behavior remains correct.

## Test/Build Signals
The decisive signals are `dg-do compile`, `-std=c99 -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -mno-autovec-segment`, `assembler-not v[ls]seg[2-8]e[123468]+.v`.
