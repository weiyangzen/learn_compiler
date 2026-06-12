# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/movqi-1.c

## Purpose
Regression test for stack initialization of a small aggregate with a bit-field. The intent is to ensure GCC does not choose an RVV QI-vector store to initialize memory when the QI vector size is not larger than `UNITS_PER_WORD`.

## Important APIs and Data Structures
The source defines `struct s { int a; int b : 1; };`, declares an external `q(struct s*)`, and initializes a local `struct s r = { 15, 0 };`. The only explicit verification API is the final `scan-assembler-times` directive looking for one scalar `sw zero,12(sp)` store.

## Control Flow
Control flow is minimal: `g` creates one stack object, initializes it, and passes its address to `q`. The important behavior is how the initializer is lowered into stack stores, especially the zeroing of the storage slot associated with the bit-field and padding state.

## Dependencies
Dependencies are RVV target compilation with `-march=rv32gcv -mabi=ilp32 -O3`, ordinary stack frame generation, and DejaGNU assembler scanning.

## Integration Points
It integrates with GCC's aggregate initialization and store-merging logic in the presence of RVV support. The file exists so vector-capable targets do not over-apply QI-vector stores to tiny scalar stack objects.

## Risks
A regression here would usually appear as an unexpected vectorized memset-style initialization or a missing scalar zero store. Because the test checks one exact store, frame-layout changes could also affect the assembler pattern.

## Test/Build Signals
The build signal is a successful compile followed by exactly one `sw zero,12(sp)` match in the generated assembler. There is no runtime stage.
