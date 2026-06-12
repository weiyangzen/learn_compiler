# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vsub-template.h

## Purpose
This header is a reusable generator for vector subtraction RVV autovectorization tests. It centralizes loop templates and type lists so multiple compile and runtime tests can instantiate the same kernel family consistently.

## Important APIs/Data Structures
Macros: TEST_TYPE, TEST2_TYPE, TEST3_TYPE, TEST4_TYPE, TEST_ALL. Concrete function names are synthesized through token-pasting macros rather than being spelled out literally in the header body. Primary scalar types covered: int, int8_t, uint8_t, int16_t, uint16_t, int32_t, uint32_t, int64_t, uint64_t, _Float16.

## Control Flow
The file relies on macro expansion through TEST_TYPE, TEST2_TYPE, TEST3_TYPE, TEST4_TYPE and sibling helpers to stamp out related kernels or harness fragments. It contains 4 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. The file depends on the surrounding GCC testsuite harness for target selection and default compile/run behavior.

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vsub-run.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vsub-rv32gcv-nofm.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vsub-rv32gcv.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vsub-rv64gcv-nofm.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vsub-rv64gcv.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vsub-zvfh-run.c. Its main integration point is inclusion by sibling translation units that attach the actual DejaGnu compile or run directives.

## Risks
The file is highly macro-driven, which broadens type coverage but can make a failure report less local than the underlying code-generation issue.

## Test/Build Signals
No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
