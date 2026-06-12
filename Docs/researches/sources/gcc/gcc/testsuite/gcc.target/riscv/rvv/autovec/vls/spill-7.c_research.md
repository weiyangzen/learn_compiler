# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/spill-7.c

## Purpose
This file tests spilling of double-precision vector types (`v1df` through `v512df`) across artificial register pressure. It mirrors `spill-4.c` structurally but uses `df` vector aliases.

## Important APIs/Data Structures
- Ten explicit `spill_N` functions preserve one `df` vector local across `exhaust_vector_regs()`.
- The local vector types are floating (`v1df`, `v2df`, ...), but the function parameters are typed as `int64_t *`, which suggests the test treats them as raw 64-bit lane storage rather than semantically typed `double *`.
- Final directives count `vle64.v`, `vse64.v`, and stack adjustments.

## Control Flow
Each function loads a vector from `in`, calls the pressure helper, emits an empty memory-clobber asm, and stores the vector to `out`. The control flow is intentionally minimal so spill behavior dominates the emitted code.

## Dependencies
The file depends on `def.h`, RVV support, and the external `exhaust_vector_regs()` helper. It also uses disabled scheduling passes like the other spill regressions.

## Integration Points
It exercises RVV spill handling for double-width floating vector registers while reusing integer-typed pointers as the memory source/sink. That makes it a useful test of raw register preservation independent of floating computation.

## Risks
The pointer/type mismatch is the main local risk: it likely works because the test cares only about bit patterns and load/store width, but it is less self-documenting than using `double *`. Exact frame-layout scans remain fragile as well.

## Test/Build Signals
The assembler must contain 20 `vle64.v` loads, 20 `vse64.v` stores, and the exact stack-adjustment distribution given in the file, including three `-2048` frame changes and one `2032` recovery.
