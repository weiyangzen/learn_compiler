# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/spill-4.c

## Purpose
This file tests spill/reload behavior for fixed-length 64-bit integer vectors from `v1di` through `v512di`. It ensures the allocator preserves wide RVV locals correctly across a pressure-heavy call.

## Important APIs/Data Structures
- Ten explicit `spill_N` functions follow the same load, pressure, barrier, and store sequence.
- The vector aliases are `di` forms, meaning 64-bit integer elements.
- Final assembler checks count `vle64.v`, `vse64.v`, and several stack-adjustment sizes.

## Control Flow
The control flow is simple and uniform: load vector local, call `exhaust_vector_regs()`, use an empty memory-clobber asm to block unwanted motion, then store the vector back out. There are no loops or branches.

## Dependencies
The file depends on `def.h`, RVV support, and the external pressure helper. It also uses disabled scheduling passes to stabilize emitted spill code.

## Integration Points
Its integration surface is the register allocator and frame layout code for wide integer RVV vectors. The file does not test arithmetic correctness; it tests preservation under pressure.

## Risks
Wide-vector frame allocation is a moving target, so exact stack counts can become stale. Because the helper definition is not part of the allowed subset, the report can only infer that it is meant to force spills.

## Test/Build Signals
Expected signals are 20 `vle64.v` loads, 20 `vse64.v` stores, and the exact stack-adjustment pattern listed in the file, including three `addi sp,sp,-2048` sites and one `addi sp,sp,2032`.
