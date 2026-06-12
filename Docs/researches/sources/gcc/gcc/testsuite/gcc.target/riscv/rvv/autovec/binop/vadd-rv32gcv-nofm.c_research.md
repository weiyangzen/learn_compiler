# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vadd-rv32gcv-nofm.c

## Purpose
This is a compile-focused RVV autovectorization test for vector addition. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
The file mainly contributes directives and a single loop kernel rather than a reusable API surface.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: vadd-template.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mcmodel=medlow -mrvv-vector-bits=scalable -fdump-tree-optimized-details -fno-pie" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mcmodel=medlow -mrvv-vector-bits=scalable -fdump-tree-optimized-details -fno-pie" }; { dg-final { scan-assembler-times {\tvadd\.vv} 16 } }; { dg-final { scan-assembler-times {\tvadd\.vi} 8 } } Key build/test checks: { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mcmodel=medlow -mrvv-vector-bits=scalable -fdump-tree-optimized-details -fno-pie" } | { dg-final { scan-assembler-times {\tvadd\.vv} 16 } } | { dg-final { scan-assembler-times {\tvadd\.vi} 8 } } | { dg-final { scan-assembler-times {\tvfadd\.vv} 9 } } | { dg-final { scan-assembler-not {\tvfadd\.vf} } } | { dg-final { scan-tree-dump-times "\.COND_LEN_ADD" 9 "optimized" } }
