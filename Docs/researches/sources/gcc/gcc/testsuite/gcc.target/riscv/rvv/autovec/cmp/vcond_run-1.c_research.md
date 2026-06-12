# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cmp/vcond_run-1.c

## Purpose
This is a runtime validation for vector conditional select lowering in the GCC RISC-V RVV autovectorizer testsuite. It builds concrete inputs, executes the generated kernel(s), and checks that vectorized execution matches the scalar reference behavior expected by the test.

## Important APIs/Data Structures
Macros: N, TEST_VCOND_VAR, TEST_VCOND_IMM. Primary scalar types covered: int, char.

## Control Flow
The file relies on macro expansion through N, TEST_VCOND_VAR, TEST_VCOND_IMM to stamp out related kernels or harness fragments. It contains 4 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There are 2 explicit conditional branch(es), usually for predicate selection, validation, or guarding expected mismatch cases. A `main` function drives the test by preparing buffers, invoking the generated routines, and aborting or asserting on the first semantic mismatch.

## Dependencies
Includes: vcond-1.c. Relevant DejaGnu options: { dg-additional-options "-mrvv-vector-bits=scalable" }

## Integration Points
It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
DejaGnu directives: { dg-do run { target { riscv_v } } }; { dg-additional-options "-mrvv-vector-bits=scalable" } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
