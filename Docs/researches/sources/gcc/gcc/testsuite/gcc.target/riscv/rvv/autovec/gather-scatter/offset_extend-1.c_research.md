# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/offset_extend-1.c

## Purpose
Compile-only code-generation test for offset extension on RV64, checking that 32-bit scalar indices are widened and shifted into a legal RVV gather address form.

## Important APIs/Data Structures
The file defines one kernel, `f`, with `restrict` pointers to destination, source, and scalar index arrays plus an explicit trip count `n`. There are no helper macros here; the test focuses on the exact shape of the lowered addressing sequence.

## Control Flow
The function executes a single counted loop and computes `y[i] = x[indices[i]] + 1`. Because `indices` is `int *` on an RV64 target, the backend must extend and scale each offset before it can use an RVV indexed load.

## Dependencies
Depends only on compile-mode `dg` directives and the fixed target options `-march=rv64gcv -mabi=lp64d`. Unlike the other files, it does not need `stdint-gcc.h` or a vectorizer dump.

## Integration Points
This file ties the loop vectorizer to a very specific RV64 addressing contract: generic indexed loads must become a 64-bit RVV gather with explicit shift and sign-extension operations visible in the final assembly.

## Risks
The test is intentionally brittle with respect to backend combines and mnemonic spelling. A correct alternative lowering that hides the same semantics behind different instructions would still fail the scan.

## Test/Build Signals
`/* { dg-do compile } */`. It expects `vluxei64.v`, `vsll.vi`, and `vsext.vf2` in the assembler output while forbidding `vluxei32.v`; options are `-march=rv64gcv -mabi=lp64d`.
