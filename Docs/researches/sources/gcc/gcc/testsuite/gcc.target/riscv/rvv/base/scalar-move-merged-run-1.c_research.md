# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/scalar-move-merged-run-1.c

## Purpose
Validates scalar-to-vector or vector-to-scalar move lowering in `scalar-move-merged-run-1.c`, including the exact `vsetvl*` setup and transfer instruction selection.

## Important APIs/Data Structures
- Named functions defined or exposed by the file are `init_vl`, `main`.
- Macro expansion is part of the effective data model, because many tests generate families of functions or typedefs from a single template.

## Control Flow
A small `main` entry point drives setup, invokes the RVV worker routine, and aborts on mismatch. The test logic is intentionally linear so the observable signal comes from the final value check rather than complex branching.

## Dependencies
- The file is mostly self-contained apart from the GCC testsuite harness and the RVV intrinsic headers it includes.

## Integration Points
- Integrates with the GCC RISC-V RVV testsuite as a single translation unit whose success is determined by compile acceptance.

## Risks
- The runtime oracle is narrow and usually checks one final value, so it proves the reported bug but not full surrounding semantic coverage.

## Test/Build Signals
- Uses directive `dg-options "-O3" `.
