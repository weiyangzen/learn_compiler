# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/gather_load_run-7.c

## Purpose
Runtime regression harness for `gather_load_64-7.c` that checks gather-add kernels produce correct elementwise results on an RVV-capable target.

## Important APIs/Data Structures
The file includes `gather_load_64-7.c` directly, defines a `RUN_LOOP(DATA_TYPE, BITS)` macro, and expands it 11 times. Each expansion allocates `dest`, `dest2`, `src`, and `indices` arrays and then calls the included `f_<type>` kernel; representative instantiations are `int8_t`/32-bit, `uint8_t`/32-bit, `int16_t`/32-bit, `uint16_t`/32-bit.

## Control Flow
For each instantiation, the harness fills arrays with deterministic arithmetic progressions, invokes the gather kernel, and then uses `assert` to compare every lane against the scalar reference `dest2[i] + src[indices[i]]`. The data are sized to 128 elements in the simple harnesses and to 202 elements in the paired-index stress harness.

## Dependencies
Depends on the sibling source include `gather_load_64-7.c`, `<assert.h>`, and the DejaGnu `riscv_v` run target. The file-specific options are `-mcmodel=medany`.

## Integration Points
This harness is the runtime backstop for the corresponding compile-only vectorization test, turning a successful compile into an end-to-end semantic check under the RISC-V testsuite runner.

## Risks
The harness only validates one deterministic input pattern per instantiation and assumes in-bounds indices, so it can miss aliasing and adversarial-address cases. Also, it carries `-mcmodel=medany` because the default code model was observed to exceed its addressing limits.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */`. It relies on runtime `assert` checks rather than dump scans, and it covers 11 instantiated kernels from `gather_load_64-7.c`.
