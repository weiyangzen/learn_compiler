# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vrolr-run.c

## Purpose
This is a runtime validation for rotate and bit-manipulation idioms in the GCC RISC-V RVV autovectorizer testsuite. It builds concrete inputs, executes the generated kernel(s), and checks that vectorized execution matches the scalar reference behavior expected by the test.

## Important APIs/Data Structures
Macros: ARRAY_SIZE, CIRCULAR_LEFT_SHIFT_ARRAY, CIRCULAR_RIGHT_SHIFT_ARRAY, TEST_SHIFT_OPERATIONS. Named functions/entry points present in this file: main. Primary scalar types covered: int, uint8_t, uint16_t, uint32_t, uint64_t.

## Control Flow
The file relies on macro expansion through ARRAY_SIZE, CIRCULAR_LEFT_SHIFT_ARRAY, CIRCULAR_RIGHT_SHIFT_ARRAY, TEST_SHIFT_OPERATIONS to stamp out related kernels or harness fragments. It contains 7 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. A `main` function drives the test by preparing buffers, invoking the generated routines, and aborting or asserting on the first semantic mismatch.

## Dependencies
Includes: stdint-gcc.h, assert.h, stdio.h, stdint.h, assert.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -fno-vect-cost-model" }

## Integration Points
It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-do run }; { dg-require-effective-target "riscv_zvbb_ok" }; { dg-add-options "riscv_v" }; { dg-add-options "riscv_zvbb" } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
