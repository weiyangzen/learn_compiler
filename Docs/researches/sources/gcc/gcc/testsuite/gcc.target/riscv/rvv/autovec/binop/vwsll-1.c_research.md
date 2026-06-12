# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vwsll-1.c

## Purpose
This is a compile-focused RVV autovectorization test for widening shift-left logical patterns. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
The file mainly contributes directives and a single loop kernel rather than a reusable API surface.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: vwsll-template.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -fno-vect-cost-model" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-do compile { target { ! riscv_abi_e } } }; { dg-add-options "riscv_v" }; { dg-add-options "riscv_zvbb" }; { dg-additional-options "-std=c99 -fno-vect-cost-model" } Key build/test checks: { dg-final { scan-assembler-times {\tvwsll\.vv} 3 } } | { dg-final { scan-assembler-times {\tvwsll\.vx} 3 } } | { dg-final { scan-assembler-times {\tvwsll\.vi} 3 } }
