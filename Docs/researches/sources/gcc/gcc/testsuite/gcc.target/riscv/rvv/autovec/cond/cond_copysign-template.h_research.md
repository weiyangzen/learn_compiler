# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_copysign-template.h

## Purpose
This header is a reusable generator for predicated copysign/xorsign lowering RVV autovectorization tests. It centralizes loop templates and type lists so multiple compile and runtime tests can instantiate the same kernel family consistently.

## Important APIs/Data Structures
Macros: TEST_TYPE, TEST_TYPE2, TEST_TYPE3, TEST_TYPE4, TEST_TYPE5, TEST_TYPE6, TEST_ALL. Concrete function names are synthesized through token-pasting macros rather than being spelled out literally in the header body. Primary scalar types covered: int, _Float16, float, double.

## Control Flow
The file relies on macro expansion through TEST_TYPE, TEST_TYPE2, TEST_TYPE3, TEST_TYPE4 and sibling helpers to stamp out related kernels or harness fragments. It contains 6 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. The file depends on the surrounding GCC testsuite harness for target selection and default compile/run behavior.

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_copysign-run.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_copysign-rv32gcv.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_copysign-rv64gcv.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_copysign-zvfh-run.c. Its main integration point is inclusion by sibling translation units that attach the actual DejaGnu compile or run directives.

## Risks
Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
