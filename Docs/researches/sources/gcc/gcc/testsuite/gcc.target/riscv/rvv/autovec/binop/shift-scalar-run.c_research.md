# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/shift-scalar-run.c

## Purpose
This is a runtime validation for shift operations in the GCC RISC-V RVV autovectorizer testsuite. It builds concrete inputs, executes the generated kernel(s), and checks that vectorized execution matches the scalar reference behavior expected by the test.

## Important APIs/Data Structures
The file mainly contributes directives and a single loop kernel rather than a reusable API surface.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: shift-scalar-template.h. Relevant DejaGnu options: { dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl" }

## Integration Points
It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
This kernel family is sensitive to signedness, operand widths, and edge values, so the selected constants and type matrix are part of the specification, not incidental setup.

## Test/Build Signals
DejaGnu directives: { dg-do run { target { riscv_v } } }; { dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=zvl" } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
