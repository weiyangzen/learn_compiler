# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/mask_gather_load_run-11.c

## Purpose
Runtime regression harness for `mask_gather_load_64-11.c` that checks masked gather-add kernels preserve both updated and untouched lanes.

## Important APIs/Data Structures
The file includes `mask_gather_load_64-11.c` directly, expands `RUN_LOOP(DATA_TYPE, BITS)` or `RUN_LOOP(DATA_TYPE, INDEX_TYPE)` 88 times, and allocates `dest`, `dest2`, `src`, `indices`, and `cond` arrays for each expansion. Representative instantiations are `int8_t`/int8_t-bit, `uint8_t`/int8_t-bit, `int16_t`/int8_t-bit, `uint16_t`/int8_t-bit.

## Control Flow
Each expansion seeds deterministic source, destination, index, and mask values, invokes the included kernel, and then asserts that active lanes match the expected gathered value while inactive lanes remain equal to the saved baseline. Simple harnesses use 128 elements; the paired masked stress harness uses 202-element buffers and validates even/odd lane rules separately.

## Dependencies
Depends on the sibling source include `mask_gather_load_64-11.c`, `<assert.h>`, and the DejaGnu `riscv_v` run target. The file-specific options are `-mcmodel=medany`.

## Integration Points
This file converts the masked compile-only vectorization case into a semantic execution test, ensuring RVV predication does not silently update masked-off lanes.

## Risks
Coverage is still limited to one synthetic mask pattern and valid indices, so it may miss corner cases around dense masks, duplicate indices, or unusual floating-point payloads. It also uses `-mcmodel=medany` to sidestep target-addressing issues in this configuration.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */`. It relies on runtime `assert` checks and covers 88 instantiated kernels from `mask_gather_load_64-11.c`.
