# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-3.c

## Purpose
RVV code-generation regression for 32-bit integer vector moves. It ensures GCC lowers plain copies of signed and unsigned 32-bit RVV objects to `vle32`/`vse32` or the expected whole-register `vl?re32`/`vs?r` pairs.

## Important APIs and Data Structures
The source relies on `riscv_vector.h` typedefs such as `vint32mf2_t`, `vint32m8_t`, `vuint32mf2_t`, and `vuint32m8_t`. The effective test API is the assembly regex embedded above each wrapper and consumed by `check-function-bodies`.

## Control Flow
Functions `mov3` through `mov12` are straight-line wrappers with one load and one store. Fractional LMUL is represented by the `mf2` form, while LMUL 1, 2, 4, and 8 are expected to become whole-register move instructions.

## Dependencies
Dependencies are the RVV target flags `-march=rv32gcv -mabi=ilp32d -O3`, `riscv_vector.h`, and the DejaGNU body-checker.

## Integration Points
The file integrates into GCC's RISC-V backend tests as a narrow regression for how 32-bit vector object copies are recognized and emitted.

## Risks
Because the file checks exact instruction families, it can fail when the backend changes copy canonicalization or uses equivalent but differently spelled sequences. The direct pointer casts also mean the test intentionally focuses on codegen shape, not strict-aliasing behavior.

## Test/Build Signals
The build signal is successful compilation plus body regex matches for every function. No runtime behavior is exercised.
