# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/shift-4.c

## Purpose
This file tests signed immediate right shifts by a fixed amount of `7`. It covers the same fixed-length width matrix as the vector-vector shift tests and checks whether GCC lowers those cases to `vsra.vi`.

## Important APIs/Data Structures
- `DEF_OP_VI_7(shift, n, type, >>)` is the core generator and bakes the immediate value `7` into each instantiated case.
- The type/width coverage is 46 total cases over signed 8-, 16-, 32-, and 64-bit integers.
- DejaGnu requires `vsra.vi` 42 times and forbids `csrr`.

## Control Flow
The source contributes only macro declarations. The likely generated body is a straight-line vector shift by an immediate constant, after which the testsuite inspects the emitted assembly.

## Dependencies
This file depends on `def.h`, RVV support, and disabled instruction scheduling to keep scan results stable. It shares the same compilation profile as the rest of the shift family.

## Integration Points
The key integration point is GCC's recognition that a constant shift amount of `7` can be encoded as an RVV immediate shift. The less-than-total instruction count means the test also tracks where immediate lowering does not happen.

## Risks
The distinction between immediate and non-immediate lowering is heuristic-sensitive. Since helper expansion is external, the report cannot explain which specific generated cases account for the four non-`vsra.vi` outcomes.

## Test/Build Signals
The required outcome is exactly 42 `vsra.vi` instructions using immediate `7`, with no `csrr` anywhere in the assembly.
