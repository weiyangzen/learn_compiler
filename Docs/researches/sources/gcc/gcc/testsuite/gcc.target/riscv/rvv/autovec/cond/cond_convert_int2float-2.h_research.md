# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_int2float-2.h

## Purpose
This header is a reusable generator for predicated int-to-float conversion RVV autovectorization tests. It centralizes loop templates and type lists so multiple compile and runtime tests can instantiate the same kernel family consistently.

## Important APIs/Data Structures
Macros: DEF_LOOP, TEST_ALL_X2F_SAME, TEST_ALL_X2F_WIDER, TEST_ALL_X2F_NARROWER. Concrete function names are synthesized through token-pasting macros rather than being spelled out literally in the header body. Primary scalar types covered: int, uint16_t, _Float16, int16_t, uint32_t, float, int32_t, uint64_t, double, int64_t.

## Control Flow
The file relies on macro expansion through DEF_LOOP, TEST_ALL_X2F_SAME, TEST_ALL_X2F_WIDER, TEST_ALL_X2F_NARROWER to stamp out related kernels or harness fragments. It contains 1 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. The file depends on the surrounding GCC testsuite harness for target selection and default compile/run behavior.

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_int2float-rv32-1.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_int2float-rv32-2.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_int2float-rv64-2.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_int2float_run-2.c. Its main integration point is inclusion by sibling translation units that attach the actual DejaGnu compile or run directives.

## Risks
Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
