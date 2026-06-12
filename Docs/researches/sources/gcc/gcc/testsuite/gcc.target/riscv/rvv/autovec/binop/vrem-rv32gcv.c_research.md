# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vrem-rv32gcv.c

## Purpose
This is a compile-focused RVV autovectorization test for vector remainder. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
The file mainly contributes directives and a single loop kernel rather than a reusable API surface.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: vrem-template.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl -fdump-tree-optimized-details" }

## Integration Points
Its main integration point is inclusion by sibling translation units that attach the actual DejaGnu compile or run directives.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl -fdump-tree-optimized-details" }; { dg-final { scan-assembler-times {\tvrem\.vv} 8 } }; { dg-final { scan-assembler-not {\tvrem\.vx} } }; { dg-final { scan-assembler-times {\tvremu\.vv} 8 } } Key build/test checks: { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl -fdump-tree-optimized-details" } | { dg-final { scan-assembler-times {\tvrem\.vv} 8 } } | { dg-final { scan-assembler-not {\tvrem\.vx} } } | { dg-final { scan-assembler-times {\tvremu\.vv} 8 } } | { dg-final { scan-assembler-not {\tvremu\.vx} } } | { dg-final { scan-tree-dump-times "\.COND_LEN_MOD" 16 "optimized" } }
