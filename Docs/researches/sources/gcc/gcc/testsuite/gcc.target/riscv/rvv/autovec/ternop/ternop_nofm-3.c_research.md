# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/ternop/ternop_nofm-3.c

## Purpose
This compile-only wrapper reruns ternary-op variant 3 without the fused-math assumption and checks optimized-tree internal RVV operations instead of only final fused opcodes.

## Important APIs/Data Structures
It adds no new executable loop body; the substantive API is the include of `ternop-3.c` plus the `dg-final` checks for internal vectorizer names such as `COND_LEN_FMA` or `COND_LEN_FNMS` where applicable.

## Control Flow
All loop control flow lives in the included `ternop-*.c` source. This wrapper changes the expected lowering contract, not the scalar semantics.

## Dependencies
Its direct dependency is `ternop-3.c`. It also depends on tree-dump generation through `-fdump-tree-optimized-details` and on scalable RVV codegen.

## Integration Points
This file is the compile-time partner of the `ternop_nofm_run-*` wrappers. It lets the testsuite distinguish “semantics still pass” from “vectorizer still forms the intended non-fused internal node.”

## Risks
Tree-dump pattern checks are especially brittle because they name compiler-internal operations, not just final instructions. Refactoring inside the vectorizer can require test updates even when generated code quality stays acceptable.

## Test/Build Signals
The important signals are `dg-do compile`, `-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fdump-tree-optimized-details -fno-schedule-insns -fno-vect-cost-model`, `assembler vmacc.vv x8`, `assembler vfma[c-d][c-d].vv x9`, `assembler vmv x11`, `optimized dump COND_LEN_FMA x9`.
