# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm.h

## Purpose
This header is the shared type-and-helper foundation for the `perm-*` and several shuffle tests. It centralizes vector typedefs and reusable initialization/check macros so individual test files can focus on permutation patterns and codegen expectations.

## Important APIs/Data Structures
It defines fixed-size vector types for signed integers, floating-point scalars, and multiple lane counts: `vnx2qi` through `vnx128qi`, `vnx2hi` through `vnx64hi`, `vnx2si` through `vnx32si`, `vnx2di` through `vnx16di`, `vnx2sf` through `vnx32sf`, and `vnx2df` through `vnx16df`. The main macros are `INIT_PERMUTE`, `CHECK_PERMUTE_SINGLE`, `CHECK_PERMUTE_REVERSE`, and `CHECK_PERMUTE_DOUBLE`.

## Control Flow
The header itself has no runtime flow, but its macros generate the recurring test structure. `INIT_PERMUTE` fills paired input vectors with affine sequences, and the check macros validate constant-lane, reverse-order, or doubled-index permutation results.

## Dependencies
It includes `<stdint-gcc.h>` and depends on GCC's `vector_size` attribute and `__builtin_abort`. It is consumed by multiple compile-only and run-based RVV tests.

## Integration Points
This header is the common contract between permutation generators and their runtime harnesses. It lets compile tests and run tests share type names and reference-value logic, reducing duplication and keeping cross-file expectations aligned.

## Risks
There are no include guards, which is acceptable in this testsuite style but fragile outside it. The check macros assume exact equality and direct indexing on GCC vector types, so they are tightly coupled to GCC extension semantics.

## Test/Build Signals
There are no dejagnu directives in the header itself. Its correctness is signaled indirectly by the large number of dependent `perm_*` and shuffle tests that compile and run successfully.
