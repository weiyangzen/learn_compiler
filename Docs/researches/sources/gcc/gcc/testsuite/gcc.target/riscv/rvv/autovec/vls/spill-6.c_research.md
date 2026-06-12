# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/spill-6.c

## Purpose
This file is the single-precision floating spill regression. It checks that `v1sf` through `v1024sf` values survive a pressure-heavy call via correct spilling and reloading.

## Important APIs/Data Structures
- Eleven explicit `spill_N` functions are written by hand instead of being macro-generated.
- The vector aliases use the `sf` suffix for `float` lanes.
- DejaGnu scans look for `vle32.v`, `vse32.v`, and a specific stack-frame adjustment distribution.

## Control Flow
Each routine loads a vector, keeps it live across `exhaust_vector_regs()`, emits an empty memory-clobber asm, and stores the result back out. This straight-line structure is tuned to make allocator behavior observable.

## Dependencies
The file depends on `def.h`, the external pressure helper, RVV support, and disabled scheduler passes.

## Integration Points
It probes GCC's register allocator and RVV memory-op emission for fixed-length `float` vectors. Like the other spill tests, it integrates more with code generation internals than with any runtime API.

## Risks
The exact frame-layout counts are brittle and may fail after benign backend improvements. The helper's pressure effect is assumed rather than directly demonstrated inside the allowed sources.

## Test/Build Signals
Passing output contains 22 `vle32.v` loads, 22 `vse32.v` stores, and the stack-adjustment pattern enumerated in the file, including three `addi sp,sp,-2048` occurrences.
