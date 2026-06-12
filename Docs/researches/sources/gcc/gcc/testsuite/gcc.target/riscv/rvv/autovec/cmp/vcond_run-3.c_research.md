# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cmp/vcond_run-3.c

## Purpose
This is a runtime validation for vector conditional select lowering in the GCC RISC-V RVV autovectorizer testsuite. It builds concrete inputs, executes the generated kernel(s), and checks that vectorized execution matches the scalar reference behavior expected by the test.

## Important APIs/Data Structures
Macros: TEST_EXCEPTIONS.

## Control Flow
The file relies on macro expansion through TEST_EXCEPTIONS to stamp out related kernels or harness fragments. Most executable structure is implicit, either because the file is mostly directives or because included templates provide the loop bodies. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: vcond_run-2.c. Relevant DejaGnu options: { dg-additional-options "-mrvv-vector-bits=scalable -fno-trapping-math" }

## Integration Points
It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
DejaGnu directives: { dg-do run { target { riscv_v } } }; { dg-additional-options "-mrvv-vector-bits=scalable -fno-trapping-math" }; { dg-require-effective-target fenv_exceptions } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
