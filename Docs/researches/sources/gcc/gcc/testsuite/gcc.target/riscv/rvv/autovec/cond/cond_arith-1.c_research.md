# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_arith-1.c

## Purpose
This is a compile-focused RVV autovectorization test for predicated arithmetic. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
Macros: TEST, TEST_TYPE, TEST_TYPE2, TEST_ALL. Primary scalar types covered: int, int8_t, uint8_t, int16_t, uint16_t, int32_t, uint32_t, int64_t, uint64_t, _Float16.

## Control Flow
The file relies on macro expansion through TEST, TEST_TYPE, TEST_TYPE2, TEST_ALL to stamp out related kernels or harness fragments. It contains 1 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. Relevant DejaGnu options: { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -ffast-math -fdump-tree-optimized-details" }

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_arith-11.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_arith-2.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_arith_run-1.c. It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes. Floating-point coverage is intentionally exercised under `-ffast-math`, which is useful for vectorization but weaker than strict IEEE validation.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -ffast-math -fdump-tree-optimized-details" }; { dg-final { scan-tree-dump-times "\.COND_LEN_DIV" 8 "optimized" } }; { dg-final { scan-tree-dump-times "\.COND_LEN_MOD" 8 "optimized" } } Key build/test checks: { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -ffast-math -fdump-tree-optimized-details" } | { dg-final { scan-tree-dump-times "\.COND_LEN_DIV" 8 "optimized" } } | { dg-final { scan-tree-dump-times "\.COND_LEN_MOD" 8 "optimized" } } | { dg-final { scan-tree-dump-times "\.COND_ADD" 11 "optimized" } } | { dg-final { scan-tree-dump-times "\.COND_SUB" 11 "optimized" } } | { dg-final { scan-tree-dump-times "\.COND_MUL" 11 "optimized" } }
