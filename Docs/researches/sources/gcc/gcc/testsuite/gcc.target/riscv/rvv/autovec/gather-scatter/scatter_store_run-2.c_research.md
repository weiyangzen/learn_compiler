# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/scatter_store_run-2.c

## Purpose
Runtime regression harness for `scatter_store_64-2.c` that checks indexed stores write the expected destination element on an RVV-capable target.

## Important APIs/Data Structures
The file includes `scatter_store_64-2.c` directly and expands a `RUN_LOOP(DATA_TYPE, BITS)` macro 11 times. Each expansion allocates `dest`, `dest2`, `src`, and `indices` arrays and then calls the included `f_<type>` kernel; representative instantiations are `int8_t`/8-bit, `uint8_t`/8-bit, `int16_t`/16-bit, `uint16_t`/16-bit.

## Control Flow
For each instantiation, the harness fills the arrays with deterministic arithmetic sequences, invokes the scatter kernel, and asserts that each indexed destination slot equals `src[i] + 1`. The result check is intentionally direct so regressions in scatter semantics are easy to localize.

## Dependencies
Depends on the sibling source include `scatter_store_64-2.c`, `<assert.h>`, and the DejaGnu `riscv_v` run target. The file-specific options are `-mcmodel=medany`.

## Integration Points
This harness closes the loop for the matching compile-only scatter test by executing the generated code under the RISC-V vector runtime and checking observable memory updates.

## Risks
Because it only checks one generated index pattern, repeated-index or alias-sensitive corner cases are largely untested. It also uses `-mcmodel=medany` in configurations where the default code model was noted as unreliable.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */`. It relies on runtime `assert` checks and covers 11 instantiated kernels from `scatter_store_64-2.c`.
