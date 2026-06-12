# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/promote-type-for-libcall.c

## Purpose
Regression test for GCC RISC-V bug promote-type-for-libcall that preserves a reduced reproducer and checks the backend or front end behavior expected after the fix.

## Important APIs/Data Structures
Key symbols: main, N.

## Control Flow
the generated executable runs a self-checking harness and aborts on mismatches; primary entry points in this file are main.

## Dependencies
- local/system includes: stdio.h, stdlib.h.
- DejaGnu directives: dg-do run; dg-options "-ftree-slp-vectorize -funroll-loops".

## Integration Points
- integrates with the target runtime harness and requires execution support for the selected RISC-V effective target.
- reuses neighboring testsuite helpers: stdio.h, stdlib.h.

## Risks
- run tests depend on target execution availability and exact edge-case semantics, so failures may reflect simulator/runtime setup as well as compiler bugs.

## Test/Build Signals
- mode/options: dg-do run | dg-options "-ftree-slp-vectorize -funroll-loops"
- validation comes from successful execution without hitting `abort`/`__builtin_abort`
