# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-scalar-template.h

## Purpose
This header is a reusable generator for shift operations RVV autovectorization tests. It centralizes loop templates and type lists so multiple compile and runtime tests can instantiate the same kernel family consistently.

## Important APIs/Data Structures
Macros: SHIFTL, SHIFTR, TEST_ALL, SZ, TEST_VSLL, TEST_VSLLVX. Named functions/entry points present in this file: vsllvx, main. Primary scalar types covered: int, uint32_t, uint64_t.

## Control Flow
The file relies on macro expansion through SHIFTL, SHIFTR, TEST_ALL, SZ and sibling helpers to stamp out related kernels or harness fragments. It contains 7 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There are 2 explicit conditional branch(es), usually for predicate selection, validation, or guarding expected mismatch cases. A `main` function drives the test by preparing buffers, invoking the generated routines, and aborting or asserting on the first semantic mismatch.

## Dependencies
Includes: stdint-gcc.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -mrvv-vector-bits=scalable -fno-vect-cost-model --save-temps" }

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-scalar-run.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-scalar-rv32gcv.c, sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-scalar-rv64gcv.c. It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-do run }; { dg-additional-options "-std=c99 -mrvv-vector-bits=scalable -fno-vect-cost-model --save-temps" } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
