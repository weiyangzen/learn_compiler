# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-slide-run.c

## Purpose
This runtime harness validates the six slide-oriented shuffle families generated in `shuffle-slide.c`. It proves that each mask family produces the exact lane sequence encoded by its macro definition.

## Important APIs/Data Structures
The file includes `shuffle-slide.c`, reuses all six `MASK*_*` families plus `SERIES_*`, and defines `comp` plus `CHECK1` through `CHECK6` macros. It covers the same 25 vector types and permutation families as the compile-only source.

## Control Flow
Each checker builds two ascending source vectors, constructs a reference vector directly from one mask family, calls the corresponding `permuteN_TYPE` helper, and compares the output lane by lane. `main` executes all generated checker functions in order.

## Dependencies
The file depends on `shuffle-slide.c`, `perm.h`, GCC vector initialization, and RVV runtime execution with `-mrvv-max-lmul=m8 -Wno-overflow`.

## Integration Points
This file is the semantic counterpart to the strict slide-only codegen test in `shuffle-slide.c`. It ensures that the slide-based lowering not only avoids gathers and merges but also returns the precise reference lane order.

## Risks
The harness is very large because it expands six permutation families across 25 vector types, so maintenance mistakes can be expensive. It checks only the fixed mask families present in the source, not arbitrary slide offsets.

## Test/Build Signals
The run passes when every generated checker observes exact equality between the permutation result and the mask-derived reference vector. Any mismatch aborts immediately.
