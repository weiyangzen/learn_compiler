# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-rv32gcv.c

## Purpose
This is a compile-focused RVV autovectorization test for shift operations. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
The file mainly contributes directives and a single loop kernel rather than a reusable API surface.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: shift-template.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-std=c99 -fno-vect-cost-model -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl" }; { dg-final { scan-assembler-times {\tvsll\.vv} 8 } }; { dg-final { scan-assembler-times {\tvsrl\.vv} 2 } } Key build/test checks: { dg-final { scan-assembler-times {\tvsll\.vv} 8 } } | { dg-final { scan-assembler-times {\tvsrl\.vv} 2 } } | { dg-final { scan-assembler-times {\tvsra\.vv} 4 } }
