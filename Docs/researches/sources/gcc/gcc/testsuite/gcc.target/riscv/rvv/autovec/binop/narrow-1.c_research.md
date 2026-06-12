# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/narrow-1.c

## Purpose
This is a compile-focused RVV autovectorization test for narrowing shift/conversion patterns. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
Macros: TEST_TYPE, TEST_ALL. Primary scalar types covered: int, int16_t, int8_t, uint8_t, uint16_t, int32_t, uint32_t, int64_t, uint64_t.

## Control Flow
The file relies on macro expansion through TEST_TYPE, TEST_ALL to stamp out related kernels or harness fragments. It contains 1 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. Relevant DejaGnu options: { dg-additional-options "-march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model" }

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/narrow_run-1.c. It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model" }; { dg-final { scan-assembler-times {\tvnsra\.wv} 4 } }; { dg-final { scan-assembler-times {\tvnsrl\.wv} 4 } } Key build/test checks: { dg-final { scan-assembler-times {\tvnsra\.wv} 4 } } | { dg-final { scan-assembler-times {\tvnsrl\.wv} 4 } }
