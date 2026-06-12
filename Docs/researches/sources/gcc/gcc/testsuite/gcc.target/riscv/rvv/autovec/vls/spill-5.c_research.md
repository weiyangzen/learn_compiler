# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/spill-5.c

## Purpose
This source checks spill behavior for `_Float16` fixed-length vectors, covering `v1hf` through `v2048hf`. Its structure mirrors the integer spill tests but targets half-precision floating vector locals.

## Important APIs/Data Structures
- Twelve handwritten `spill_N` routines preserve one `_Float16` vector local across `exhaust_vector_regs()`.
- The vector aliases use the `hf` suffix for half-precision lanes.
- Final scans count `vle16.v`, `vse16.v`, and the same stack-adjustment pattern as the 16-bit integer spill test.

## Control Flow
Every function loads a vector from `in`, keeps it live across a register-pressure helper call, uses an empty memory-clobber asm barrier, and stores it to `out`. The pattern is designed to expose spill behavior clearly in assembly.

## Dependencies
The file depends on `def.h`, RVV plus ZVFH support, the external pressure helper, and disabled scheduling passes.

## Integration Points
It integrates with GCC's floating/vector register allocation and spill emission for half-precision fixed-length vectors. The load/store opcode choice also confirms that these values travel through ordinary RVV memory operations.

## Risks
This test inherits the same code-shape fragility as the other spill files. It also assumes that using `_Float16` vectors does not trigger alternative calling or save/restore behavior that would change exact counts.

## Test/Build Signals
The file expects 24 `vle16.v` loads, 24 `vse16.v` stores, and the listed stack-adjustment counts, including three large `-2048` frame changes and one compensating `2032`.
