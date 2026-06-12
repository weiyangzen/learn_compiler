# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave.c

## Purpose
This compile-only test validates low-half and high-half interleaving shuffles across fixed-length RVV vectors. It checks that GCC emits a mix of slide and gather instructions for these structured interleave masks.

## Important APIs/Data Structures
The file includes `perm.h`, defines low-half masks `MASKL_*` and high-half masks `MASKH_*`, and generates `permute1_TYPE` and `permute2_TYPE` functions for 24 vector types. `MASKL_*` selects lanes `(0, N, 1, N+1, ...)` from the two inputs, while `MASKH_*` begins at the halfway point.

## Control Flow
Each generated helper performs one constant `__builtin_shufflevector` and stores the result. The final assembler checks require 24 `vslideup`, 24 `vslidedown`, and 48 `vrgather`.

## Dependencies
Dependencies are `perm.h`, GCC vector shuffle lowering, and RV64GCV compilation with `-mrvv-max-lmul=m8`. `noipa` stabilizes function bodies for counting.

## Integration Points
This file is the codegen half of the interleave shuffle pair, with `shuffle-interleave-run.c` acting as the semantic harness. It tests a common vector-lane rearrangement pattern that mixes both source vectors in a regular stride.

## Risks
Assembler counts assume one particular lowering plan that may evolve over time. Only the low-half and high-half interleaving masks are exercised.

## Test/Build Signals
The test passes when the assembly contains exactly 24 `vslideup`, 24 `vslidedown`, and 48 `vrgather` instructions across all generated functions.
