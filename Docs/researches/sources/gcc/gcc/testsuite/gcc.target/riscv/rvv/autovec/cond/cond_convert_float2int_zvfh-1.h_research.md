# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_float2int_zvfh-1.h

## Purpose
This header is a reusable generator for predicated _Float16-to-int conversion RVV autovectorization tests. It centralizes loop templates and type lists so multiple compile and runtime tests can instantiate the same kernel family consistently.

## Important APIs/Data Structures
Macros: DEF_LOOP, TEST_ALL_F2X_SAME, TEST_ALL_F2X_WIDER, TEST_ALL_F2X_NARROWER. Concrete function names are synthesized through token-pasting macros rather than being spelled out literally in the header body. Primary scalar types covered: int, _Float16, uint16_t, int16_t, uint32_t, int32_t, uint64_t, int64_t, uint8_t, int8_t.

## Control Flow
The file relies on macro expansion through DEF_LOOP, TEST_ALL_F2X_SAME, TEST_ALL_F2X_WIDER, TEST_ALL_F2X_NARROWER to stamp out related kernels or harness fragments. It contains 1 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. The file depends on the surrounding GCC testsuite harness for target selection and default compile/run behavior.

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_float2int_zvfh-rv32-1.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_float2int_zvfh-rv64-1.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_convert_float2int_zvfh_run-1.c. Its main integration point is inclusion by sibling translation units that attach the actual DejaGnu compile or run directives.

## Risks
Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
