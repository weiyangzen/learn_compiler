# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-template.h

## Purpose
This header is a reusable generator for shift operations RVV autovectorization tests. It centralizes loop templates and type lists so multiple compile and runtime tests can instantiate the same kernel family consistently.

## Important APIs/Data Structures
Macros: TEST1_TYPE, TEST2_TYPE, TEST_ALL. Concrete function names are synthesized through token-pasting macros rather than being spelled out literally in the header body. Primary scalar types covered: int, int8_t, uint8_t, int16_t, uint16_t, int32_t, uint32_t, int64_t, uint64_t.

## Control Flow
The file relies on macro expansion through TEST1_TYPE, TEST2_TYPE, TEST_ALL to stamp out related kernels or harness fragments. It contains 2 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. The file depends on the surrounding GCC testsuite harness for target selection and default compile/run behavior.

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-run.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-rv32gcv.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-rv64gcv.c. Its main integration point is inclusion by sibling translation units that attach the actual DejaGnu compile or run directives.

## Risks
This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
