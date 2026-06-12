# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vwsll-template.h

## Purpose
This header is a reusable generator for widening shift-left logical patterns RVV autovectorization tests. It centralizes loop templates and type lists so multiple compile and runtime tests can instantiate the same kernel family consistently.

## Important APIs/Data Structures
Macros: TEST1_TYPE, TEST2_TYPE, TEST3_TYPE, TEST_ALL. Concrete function names are synthesized through token-pasting macros rather than being spelled out literally in the header body. Primary scalar types covered: int, uint16_t, uint8_t, uint32_t, uint64_t.

## Control Flow
The file relies on macro expansion through TEST1_TYPE, TEST2_TYPE, TEST3_TYPE, TEST_ALL to stamp out related kernels or harness fragments. It contains 3 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -fno-vect-cost-model" }

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vwsll-1.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vwsll-run.c. It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-do compile { target { ! riscv_abi_e } } }; { dg-add-options "riscv_v" }; { dg-add-options "riscv_zvbb" }; { dg-additional-options "-std=c99 -fno-vect-cost-model" } Key build/test checks: { dg-final { scan-assembler-times {\tvwsll\.vv} 3 } } | { dg-final { scan-assembler-times {\tvwsll\.vx} 3 } } | { dg-final { scan-assembler-times {\tvwsll\.vi} 3 } }
