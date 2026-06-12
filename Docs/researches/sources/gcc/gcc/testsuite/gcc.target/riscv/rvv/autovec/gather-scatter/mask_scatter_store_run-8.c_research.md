# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/mask_scatter_store_run-8.c

## Purpose
Runtime regression harness for `mask_scatter_store_64-8.c` that checks masked indexed stores update only lanes whose condition value is true.

## Important APIs/Data Structures
The file includes `mask_scatter_store_64-8.c` directly, defines a `RUN_LOOP` macro, and expands it 11 times. Each expansion allocates `dest`, `dest2`, `src`, `indices`, and `cond` arrays, then invokes the included scatter kernel; representative instantiations are `int8_t`/32-bit, `uint8_t`/32-bit, `int16_t`/32-bit, `uint16_t`/32-bit.

## Control Flow
The harness populates deterministic payload, index, and mask data, executes the included kernel, and asserts that active lanes write `src[i] + 1` to `dest[indices[i]]` while masked-off lanes leave the saved destination value intact. This directly checks the externally visible effect of RVV masked scatter lowering.

## Dependencies
Depends on the sibling source include `mask_scatter_store_64-8.c`, `<assert.h>`, and the DejaGnu `riscv_v` run target. The file-specific options are `-mcmodel=medany`.

## Integration Points
This is the runtime companion to the masked scatter compile tests, verifying that predicated stores preserve inactive destinations after the vectorizer and backend have transformed the source loop.

## Risks
The harness uses one synthetic mask and one deterministic index formula, so it does not explore dense predicates, duplicate indices, or adversarial aliasing. It also uses `-mcmodel=medany` in configurations that previously exceeded the default code model limits.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */`. It relies on runtime `assert` checks and covers 11 instantiated kernels from `mask_scatter_store_64-8.c`.
