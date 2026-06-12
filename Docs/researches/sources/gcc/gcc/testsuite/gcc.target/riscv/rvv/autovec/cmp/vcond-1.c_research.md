# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cmp/vcond-1.c

## Purpose
This is a compile-focused RVV autovectorization test for vector conditional select lowering. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
Macros: DEF_VCOND_VAR, DEF_VCOND_IMM, TEST_COND_VAR_SIGNED_ALL, TEST_COND_VAR_UNSIGNED_ALL, TEST_COND_VAR_ALL, TEST_VAR_ALL, TEST_COND_IMM_SIGNED_ALL, TEST_COND_IMM_UNSIGNED_ALL. Primary scalar types covered: int, int8_t, int16_t, int32_t, int64_t, float, double, uint8_t, uint16_t, uint32_t.

## Control Flow
The file relies on macro expansion through DEF_VCOND_VAR, DEF_VCOND_IMM, TEST_COND_VAR_SIGNED_ALL, TEST_COND_VAR_UNSIGNED_ALL and sibling helpers to stamp out related kernels or harness fragments. It contains 2 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. Relevant DejaGnu options: { dg-additional-options "-march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model" }

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cmp/vcond_run-1.c. It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model" }; { dg-final { scan-assembler-times {\tvmseq\.vi} 42 } }; { dg-final { scan-assembler-times {\tvmsne\.vi} 42 } } Key build/test checks: { dg-final { scan-assembler-times {\tvmseq\.vi} 42 } } | { dg-final { scan-assembler-times {\tvmsne\.vi} 42 } } | { dg-final { scan-assembler-times {\tvmsgt\.vi} 30 } } | { dg-final { scan-assembler-times {\tvmsgtu\.vi} 12 } } | { dg-final { scan-assembler-times {\tvmslt\.vi} 8 } } | { dg-final { scan-assembler-times {\tvmsge\.vi} 8 } }
