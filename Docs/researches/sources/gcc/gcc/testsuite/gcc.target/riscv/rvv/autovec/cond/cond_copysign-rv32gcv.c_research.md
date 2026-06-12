# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_copysign-rv32gcv.c

## Purpose
This is a compile-focused RVV autovectorization test for predicated copysign/xorsign lowering. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
The file mainly contributes directives and a single loop kernel rather than a reusable API surface.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: cond_copysign-template.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -O3 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes. Floating-point coverage is intentionally exercised under `-ffast-math`, which is useful for vectorization but weaker than strict IEEE validation.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-std=c99 -O3 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math" }; { dg-final { scan-assembler-times {\tvfsgnj\.vv} 6 } }; { dg-final { scan-assembler-not {\tvfsgnj\.vf} } } Key build/test checks: { dg-final { scan-assembler-times {\tvfsgnj\.vv} 6 } } | { dg-final { scan-assembler-not {\tvfsgnj\.vf} } } | { dg-final { scan-assembler-times {\tvfsgnjx\.vv} 6 { xfail riscv*-*-* } } } | { dg-final { scan-assembler-times {\tvfsgnjn\.vv} 6 } } | { dg-final { scan-assembler-not {\tvfsgnjn\.vf} } } | { dg-final { scan-assembler-not {\tvmerge\.vvm} } }
