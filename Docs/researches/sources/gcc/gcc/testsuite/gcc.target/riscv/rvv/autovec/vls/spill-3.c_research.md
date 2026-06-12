# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/spill-3.c

## Purpose
This source checks spill behavior for fixed-length 32-bit integer vectors, covering `v1si` through `v1024si`. It is a register-allocation regression rather than a semantic vector-operation test.

## Important APIs/Data Structures
- Eleven handwritten `spill_N` functions each preserve one vector local across a call to `exhaust_vector_regs()`.
- The vector aliases use the `si` suffix for signed 32-bit lanes.
- Final DejaGnu checks count `vle32.v`, `vse32.v`, and multiple stack-frame adjustment sizes.

## Control Flow
Each function performs a load from `in`, a pressure-inducing helper call, an empty asm with a memory clobber, and a store to `out`. The pattern is identical across widths and is designed to make the allocator's spill decisions visible in assembly.

## Dependencies
This file depends on `def.h`, the uninspected `exhaust_vector_regs()` helper, RVV support, and no-scheduling options.

## Integration Points
It directly exercises GCC's RVV spill code generation and stack-frame allocation for word-sized vectors. Because every function is handwritten, the spill scenario is easier to reason about than in macro-only tests.

## Risks
The exact stack-adjustment counts are fragile against backend changes. The helper's strength is assumed, not verified from within the listed sources, so a weaker helper could silently reduce spill pressure and invalidate the test.

## Test/Build Signals
The file requires 22 `vle32.v` loads, 22 `vse32.v` stores, and the exact `addi sp,sp,...` distribution stated in the directives, including three `-2048` adjustments.
