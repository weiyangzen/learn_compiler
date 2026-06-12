# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/builtin/strncmp-run.c

## Purpose
This is a runtime validation for strncmp builtin expansion in the GCC RISC-V RVV autovectorizer testsuite. It builds concrete inputs, executes the generated kernel(s), and checks that vectorized execution matches the scalar reference behavior expected by the test.

## Important APIs/Data Structures
Macros: SZ, TEST. Named functions/entry points present in this file: main. Primary scalar types covered: int, char.

## Control Flow
The file relies on macro expansion through SZ, TEST to stamp out related kernels or harness fragments. It contains 2 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There are 1 explicit conditional branch(es), usually for predicate selection, validation, or guarding expected mismatch cases. A `main` function drives the test by preparing buffers, invoking the generated routines, and aborting or asserting on the first semantic mismatch.

## Dependencies
Includes: string.h. Relevant DejaGnu options: { dg-additional-options "-O3 -minline-strcmp" }

## Integration Points
It integrates with DejaGnu runtime execution on `riscv_v` or narrower extension predicates from the file header, so failures can come from either code generation or execution semantics.

## Risks
Builtin tests depend on front-end recognition and inlining flags in addition to RVV lowering, so option drift can move the code onto a different implementation path.

## Test/Build Signals
DejaGnu directives: { dg-do run { target { riscv_v } } }; { dg-additional-options "-O3 -minline-strcmp" } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
