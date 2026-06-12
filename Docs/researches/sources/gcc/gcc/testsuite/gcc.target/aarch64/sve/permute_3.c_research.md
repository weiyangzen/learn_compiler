# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/permute_3.c

## Purpose
This compile-only file checks shuffle recognition for 256-bit fixed-size 8-bit integer vectors. The purpose is to ensure that even very long byte-index masks still map cleanly onto the expected `zip`, `trn`, and `uzp` instructions at `.d`, `.s`, and `.h` granularities.

## Important APIs/Data Structures
Important APIs are `vint8`, the `TESTS(TYPE)` macro, and the generated functions such as `vint8_trn1_h` and `vint8_uzp2_h`. The important data structures are the long byte-index arrays passed to `__builtin_shufflevector`.

## Control Flow
Control flow is again trivial: one shuffle expression per function and an immediate return. The real logic is in the backend’s recognition of each mask as a canonical lane permutation.

## Dependencies
Dependencies are fixed-size 256-bit SVE vectors, `__builtin_shufflevector`, and little-endian AArch64 code generation. Includes: No explicit include beyond built-in front-end support.. Directives: { dg-options "-O -msve-vector-bits=256" }; { dg-final { check-function-bodies "**" "" "" { target { le } } } }

## Integration Points
This file integrates front-end shuffle masks with the AArch64 permute instruction selector for the densest element size in the family. It complements `permute_1.c` and `permute_2.c` by stressing byte-level masks.

## Risks
Byte-level permutations are easy places for alternative lowerings or canonicalizations to appear, so the one-instruction body expectations are intentionally strict and may need updates if the selector evolves.

## Test/Build Signals
Test signals are compile-only body scans under `-O -msve-vector-bits=256` with one regex block for each expected permute idiom. File directives: { dg-options "-O -msve-vector-bits=256" }; { dg-final { check-function-bodies "**" "" "" { target { le } } } }

