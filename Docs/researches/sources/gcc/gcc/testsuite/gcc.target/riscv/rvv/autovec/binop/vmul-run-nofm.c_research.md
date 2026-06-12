# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/binop/vmul-run-nofm.c

## Purpose
This is a runtime validation for vector multiplication in the GCC RISC-V RVV autovectorizer testsuite. It builds concrete inputs, executes the generated kernel(s), and checks that vectorized execution matches the scalar reference behavior expected by the test.

## Important APIs/Data Structures
The file mainly contributes directives and a single loop kernel rather than a reusable API surface.

## Control Flow
Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: vmul-run.c. Relevant DejaGnu options: { dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=scalable" }

## Integration Points
It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
The file is highly macro-driven, which broadens type coverage but can make a failure report less local than the underlying code-generation issue.

## Test/Build Signals
DejaGnu directives: { dg-do run { target { riscv_v } } }; { dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=scalable" } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
