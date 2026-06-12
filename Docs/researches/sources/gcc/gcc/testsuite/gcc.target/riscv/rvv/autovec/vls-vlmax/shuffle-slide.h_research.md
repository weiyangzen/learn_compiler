# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-slide.h

## Purpose
This header is a macro utility layer for the slide-based shuffle tests. It provides large families of lane-series generators plus parameterized permutation generator macros for 4-, 8-, 16-, 32-, 64-, and 128-lane patterns.

## Important APIs/Data Structures
It includes `perm.h` and defines `SERIES_1` through `SERIES_129`, then generator macros `PERMUTE4`, `PERMUTE8`, `PERMUTE16`, `PERMUTE32`, `PERMUTE64`, and `PERMUTE128`. It also provides cascading `TEST_4` through `TEST_128` macros to instantiate permutations across increasingly large vector types.

## Control Flow
The header has no runtime logic; its macros expand into functions that call `__builtin_shufflevector` with mask families supplied by the including source. The `TEST_*` macros recursively broaden type coverage from small to large vectors.

## Dependencies
It depends on `perm.h` and on the including file to define mask macros such as `MASK4_*`, `MASK8_*`, and so on. The header is intended for GCC tests that build many permutation functions mechanically.

## Integration Points
This header is designed to be shared by slide-oriented shuffle generators, although the listed `shuffle-slide.c` happens to inline its own mask and permutation definitions rather than including it directly. It still serves as a reusable generator template in the same subdirectory.

## Risks
The header has no include guards and contains a duplicated `#define SERIES_128(x, y)` at lines 130 and 132, which is harmless here because the replacement text is identical but would be a maintenance smell in production code. Because it is macro-only, misuse by an including file can produce hard-to-debug expansion errors.

## Test/Build Signals
There are no direct dejagnu checks in this header. Its health is inferred from successful compilation of sources that reuse its macro scheme.
