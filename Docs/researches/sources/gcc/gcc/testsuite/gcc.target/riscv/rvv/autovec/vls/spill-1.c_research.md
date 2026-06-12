# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/spill-1.c

## Purpose
This file tests spilling and reloading of fixed-length 8-bit integer RVV vectors under artificial register pressure. It defines 13 concrete functions, from `v1qi` through `v4096qi`, and checks both vector memory traffic and stack-frame sizing.

## Important APIs/Data Structures
- Each `spill_N` function manually loads one vector from `in`, stores it in a local vector variable, calls `exhaust_vector_regs()`, executes an empty `asm volatile("" ::: "memory")`, then stores the saved vector to `out`.
- The vector types (`v1qi` ... `v4096qi`) are concrete fixed-length 8-bit integer vector aliases.
- Final directives count `vle8.v`, `vse8.v`, and several `addi sp,sp,...` frame adjustments.

## Control Flow
Every function follows the same sequence: load vector, force register pressure, prevent optimization across the pressure point, then store the preserved value. The call to `exhaust_vector_regs()` is the pivotal control-flow event because it pressures the allocator into spilling.

## Dependencies
The file depends on `def.h` for vector types and the external helper `exhaust_vector_regs()`. It also depends on RVV code generation and disabled scheduling to keep spill code shape stable.

## Integration Points
This test directly exercises GCC's register allocator, spill slot sizing, and RVV load/store emission for byte vectors. The stack-adjustment scans tie it to frame layout decisions as well as vector ISA selection.

## Risks
The test is highly backend-specific: frame layout changes, prologue optimizations, or different spill slot coalescing can break exact stack-adjustment counts without changing semantics. The uninspected helper call is also assumed to be strong enough to exhaust vector registers.

## Test/Build Signals
The assembler must show 26 byte-vector loads, 26 byte-vector stores, and the exact stack-adjustment distribution listed in the directives, including three `addi sp,sp,-2048` and one `addi sp,sp,2032`.
