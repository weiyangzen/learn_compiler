# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/shift-6.c

## Purpose
This file checks signed immediate left shifts by `7` across the fixed-length RVV width matrix. It complements the right-shift tests by locking in use of `vsll.vi` where GCC currently considers that profitable/legal.

## Important APIs/Data Structures
- `DEF_OP_VI_7(shift, n, type, <<)` is instantiated 46 times across signed 8-, 16-, 32-, and 64-bit vectors.
- The file is purely macro-driven; the constant immediate is part of the macro family rather than a local variable.
- DejaGnu expects `vsll.vi` 42 times and forbids `csrr`.

## Control Flow
The handwritten source declares only generated cases. The presumed expansion is straight-line vector left-shift code whose backend lowering is validated after compilation.

## Dependencies
The test depends on `def.h`, RVV support, disabled scheduling, and `-mrvv-max-lmul=m8`. Those shared options keep it aligned with the rest of the shift suite.

## Integration Points
Its integration point is GCC's immediate left-shift lowering in the RISC-V RVV backend. The exact instruction count reflects current per-width selection decisions rather than just semantic correctness.

## Risks
As with the other immediate-shift files, backend improvements can change how many cases use the immediate instruction form. The file alone cannot explain the four cases not covered by `vsll.vi` because the helper expansion is external.

## Test/Build Signals
Success is defined as exactly 42 `vsll.vi` instructions using immediate `7`, and zero `csrr` instructions in the emitted assembly.
