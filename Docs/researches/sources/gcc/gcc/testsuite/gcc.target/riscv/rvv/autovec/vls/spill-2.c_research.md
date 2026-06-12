# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/spill-2.c

## Purpose
This file is the 16-bit integer spill regression. It validates that fixed-length `v1hi` through `v2048hi` values survive a register-pressure call by being correctly spilled and reloaded, with expected load/store and stack-frame patterns.

## Important APIs/Data Structures
- Twelve handwritten `spill_N` functions follow a uniform load-pressure-store pattern.
- The tested vector aliases are `v1hi` through `v2048hi`, representing fixed-length 16-bit integer vectors.
- The final directives count `vle16.v`, `vse16.v`, and specific `sp` adjustments.

## Control Flow
Each function loads one vector from memory, invokes `exhaust_vector_regs()` to force pressure, uses a memory-clobber empty asm as an optimization barrier, and writes the preserved vector back out. There is no branching beyond the helper call/return.

## Dependencies
The file depends on `def.h`, the external `exhaust_vector_regs()` helper, RVV compilation, and scheduler suppression flags.

## Integration Points
It targets the interaction between GCC's register allocator and RVV spill code for halfword vectors. The exact stack-adjustment checks mean it also covers frame allocation granularity for these vector sizes.

## Risks
Minor allocator or frame-layout improvements can invalidate exact stack counts. The test also assumes that the helper call consistently creates enough pressure to force the spill behavior being scanned.

## Test/Build Signals
The required signals are 24 `vle16.v` loads, 24 `vse16.v` stores, and the listed stack-adjustment counts, including three `addi sp,sp,-2048` and one positive `addi sp,sp,2032`.
