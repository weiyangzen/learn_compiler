# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/gather_load_32-1.c

## Purpose
Compile-only vectorizer test for masked gather-like memory access patterns; it checks that GCC represents the loop with the expected mask-length gather form and avoids disallowed gather opcodes.

## Important APIs/Data Structures
- Macro layer drives most coverage: INDEX8, INDEX16, INDEX32, INDEX64, TEST_LOOP, TEST_ALL
- External dependencies referenced by include: stdint-gcc.h
- Tree-dump scans act as a data structure for the test: the optimizer/vectorizer dump must contain or omit specific internal pattern names.

## Control Flow
- The core execution path is dominated by 1 `for` loop(s), which is what GCC’s RVV vectorizer is expected to recognize.

## Dependencies
- DejaGnu directives define the execution mode and target contract: dg-do compile ; dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d  -fdump-tree-vect-details" 
- Target-specific compiler options bake in RVV feature expectations via: -march=rv32gcv_zvfh -mabi=ilp32d  -fdump-tree-vect-details
- Most kernels depend on GCC’s fixed-width test typedef header `stdint-gcc.h` so the same source can map cleanly onto RV32 and RV64 variants.

## Integration Points
- Its checks also integrate with GCC middle-end dumps or body matchers, not just final machine code.
- Half-precision coverage links this file to the RVV `zvfh` feature subset and to frontend support for `_Float16`.

## Risks
- Dump-based assertions depend on internal pass names and IR spellings, so compiler refactors can cause maintenance churn.

## Test/Build Signals
- Harness mode and options: dg-do compile ; dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d  -fdump-tree-vect-details" 
- Post-pass checks: scan-tree-dump-times "vectorized 1 loops in function" 11 "vect"; scan-tree-dump " \.MASK_LEN_GATHER_LOAD" "vect"; scan-tree-dump-not " \.GATHER_LOAD" "vect"; scan-tree-dump-not " \.MASK_GATHER_LOAD" "vect"
