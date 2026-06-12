# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/narrow_run-1.c

## Purpose
This is a runtime validation for narrowing shift/conversion patterns in the GCC RISC-V RVV autovectorizer testsuite. It builds concrete inputs, executes the generated kernel(s), and checks that vectorized execution matches the scalar reference behavior expected by the test.

## Important APIs/Data Structures
Macros: RUN, RUN_ALL. Named functions/entry points present in this file: main. Primary scalar types covered: int, int16_t, int8_t, uint8_t, uint16_t, int32_t, uint32_t, int64_t, uint64_t.

## Control Flow
The file relies on macro expansion through RUN, RUN_ALL to stamp out related kernels or harness fragments. It contains 2 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. A `main` function drives the test by preparing buffers, invoking the generated routines, and aborting or asserting on the first semantic mismatch.

## Dependencies
Includes: assert.h, narrow-1.c. Relevant DejaGnu options: { dg-additional-options "-mrvv-vector-bits=scalable" }

## Integration Points
It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-do run { target { riscv_v } } }; { dg-additional-options "-mrvv-vector-bits=scalable" } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
