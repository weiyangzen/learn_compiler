# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_arith-4.c

## Purpose
This is a compile-focused RVV autovectorization test for predicated arithmetic. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
The file mainly contributes directives and a single loop kernel rather than a reusable API surface.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: cond_arith-3.c. Relevant DejaGnu options: { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -fdump-tree-optimized-details" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -fdump-tree-optimized-details" }; { dg-final { scan-tree-dump-times "\.COND_LEN_DIV" 10 "optimized" } }; { dg-final { scan-tree-dump-times "\.COND_LEN_MOD" 10 "optimized" } } Key build/test checks: { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -fdump-tree-optimized-details" } | { dg-final { scan-tree-dump-times "\.COND_LEN_DIV" 10 "optimized" } } | { dg-final { scan-tree-dump-times "\.COND_LEN_MOD" 10 "optimized" } } | { dg-final { scan-tree-dump-times "\.COND_ADD" 10 "optimized" } } | { dg-final { scan-tree-dump-times "\.COND_SUB" 10 "optimized" } } | { dg-final { scan-tree-dump-times "\.COND_MUL" 10 "optimized" } }
