# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-evenodd-run.c

## Purpose
This runtime harness validates the even-lane and odd-lane extraction semantics implemented in `shuffle-evenodd.c`. It confirms that `permute1_*` returns all even-selected elements and `permute2_*` returns all odd-selected elements from the concatenated input pair.

## Important APIs/Data Structures
It includes `shuffle-evenodd.c`, reuses `perm.h` vector types, and defines `SERIES_*` helpers to generate ascending reference vectors. The `comp` macro compares result and reference vectors lane by lane, while `CHECK1` and `CHECK2` generate per-type test functions.

## Control Flow
Each generated checker builds two source vectors, computes a reference vector from `MASKE_*` or `MASKO_*`, calls the corresponding permutation helper, and compares the result. `main` calls all generated checkers sequentially.

## Dependencies
Dependencies are `shuffle-evenodd.c`, `perm.h`, GCC vector initialization, and RVV runtime support with `-mrvv-max-lmul=m8`. The file uses source inclusion so helpers and harness live in one translation unit.

## Integration Points
This file provides semantic coverage for the codegen strategy tested in `shuffle-evenodd.c`. It ensures that the backend's chosen sequence still matches the literal mask-defined even/odd extraction contract.

## Risks
The file is repetitive and macro-heavy, so maintenance errors in mask or type lists can propagate widely. It validates only two specific permutation families, not arbitrary compress-style shuffles.

## Test/Build Signals
The test passes when every generated checker finds exact equality between the permutation output and the mask-derived reference vector. Any mismatch aborts.
