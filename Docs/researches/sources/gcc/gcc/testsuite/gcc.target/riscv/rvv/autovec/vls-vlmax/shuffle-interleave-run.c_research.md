# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-interleave-run.c

## Purpose
This runtime harness validates the interleaving semantics from `shuffle-interleave.c`. It checks that one helper interleaves the lower halves of the two inputs and the other interleaves the upper halves.

## Important APIs/Data Structures
The file includes `shuffle-interleave.c`, reuses its `MASKL_*` and `MASKH_*` mask families, and defines `SERIES_*`, `comp`, `CHECK1`, and `CHECK2` macros. It covers the same 24 vector types as the compile-only source.

## Control Flow
Each checker builds two ascending source vectors, derives a reference vector directly from the relevant mask macro, calls the permutation helper, and compares lane by lane. `main` invokes every generated checker.

## Dependencies
It depends on `shuffle-interleave.c`, `perm.h`, GCC vector initialization, and RVV runtime execution with `-mrvv-max-lmul=m8`.

## Integration Points
This file is the semantic counterpart to the assembler-constrained interleave test. It confirms that the slide/gather lowering validated in `shuffle-interleave.c` produces the correct observable lane ordering.

## Risks
The file is macro-generated and repetitive, so synchronization with the compile-only type list matters. It does not test arbitrary interleave offsets beyond the two defined families.

## Test/Build Signals
The run succeeds only if every generated checker observes exact equality between the permutation result and the mask-derived reference vector. Mismatches abort execution.
