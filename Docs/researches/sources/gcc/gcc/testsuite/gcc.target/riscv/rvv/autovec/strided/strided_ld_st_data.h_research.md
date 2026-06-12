# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/strided/strided_ld_st_data.h

## Purpose
This header provides the concrete typed datasets used by the strided runtime tests. It is the oracle source for expected sparse copy behavior across several strides and scalar types.

## Important APIs/Data Structures
It defines `N` as `32`, the lookup macros `TEST_STRIDED_LD_ST_DATA(T)` and `TEST_STRIDED_LD_ST_DATA_WRAP(T)`, and per-type arrays shaped as test-case × 4 planes × `N` elements. Each case stores stride metadata, input data, zeroed output storage, and expected output values.

## Control Flow
There is no executable control flow in this file. The structure of the data encodes stride scenarios that the shared runtime harness iterates over.

## Dependencies
It depends on `stdint-gcc.h`, `stdbool.h`, and `stddef.h`. It is consumed only by the listed `strided_ld_st-run-1-*.c` wrappers.

## Integration Points
Each run wrapper selects one typed dataset through `DATA TEST_STRIDED_LD_ST_DATA_WRAP(T)` and then passes those arrays into the generated loop and shared checker from `strided_ld_st_run.h`.

## Risks
The arrays are shared mutable fixtures: the runtime harness writes into the “output” plane in-place. If a future harness reuses a case without reinitialization, stale values could hide or create failures.

## Test/Build Signals
The signal is purely runtime: mismatches between the generated loop result and the `expect` plane trigger `__builtin_abort()` in the shared `main`.
