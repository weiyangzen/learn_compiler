# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm-2.c

## Purpose
This compile-only test narrows permutation coverage to cases where every destination lane selects source lane `31`. It verifies that the backend still uses the immediate gather form when the index fits the relevant encoding and lane count.

## Important APIs/Data Structures
The file reuses `perm.h` types and defines `MASK_*` macros that always expand to `31`. `PERMUTE` emits seven `permute_TYPE` functions for the vector types large enough to make index `31` meaningful: `vnx32qi`, `vnx64qi`, `vnx128qi`, `vnx32hi`, `vnx64hi`, `vnx32si`, and `vnx32sf`.

## Control Flow
Each generated function performs a `__builtin_shufflevector` with a constant-31 mask and stores the result. The test finishes at compile time by scanning for seven `vrgather.vi` instructions using immediate `31`.

## Dependencies
It depends on `perm.h`, the GCC vector builtin interface, and RV64GCV compile options. Unlike some neighboring tests, it does not mark the generated functions `noipa`, but the scan still expects stable codegen.

## Integration Points
This file complements `perm-1.c` by testing a larger constant index that still should remain in the immediate-gather path. Its runtime counterpart `perm_run-2.c` checks that the value selected is the expected affine-sequence lane.

## Risks
Coverage is intentionally selective: only types whose vector length can represent lane `31` are instantiated. As with other assembler-count tests, backend refactoring that preserves semantics but changes instruction choice can cause false negatives.

## Test/Build Signals
The decisive signal is `scan-assembler-times` for seven `vrgather.vi` occurrences with immediate `31`. The file is compile-only and does not include a runtime harness.
