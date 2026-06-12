# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_binop_widen_run.h

## Purpose
This header is the shared executable harness for widened floating vector-scalar binary tests such as `vfwadd`, `vfwsub`, and widened scalar-on-vector variants. Instead of consuming static golden tables, it synthesizes predictable inputs at runtime and checks the widened arithmetic exactly.

## Important APIs/data structures
The contract is `N=512`, plus includer-provided macros and aliases: `T1`, `T2`, `NAME`, `OP`, `TEST_RUN`, and `LIMIT`. `TIN` is selected from `T1` or `T2` through the optional `SINGLE` macro, allowing the same harness to exercise either narrow-input or already-widened input forms. The live data structures are stack arrays `in[N]` and `out[N]` together with a scalar `f`.

## Control flow
`main` seeds `f`, fills `in` and `out` deterministically using arithmetic-and-bitmask expressions, inserts an empty `asm volatile` memory clobber to discourage over-aggressive folding, and calls the generated widened kernel through `TEST_RUN`. It then asserts that every lane matches the scalar reference expression `((T2) in[i] OP (T2) f)` exactly.

## Dependencies
This harness depends on `assert.h` and on a precise macro handshake with the driver file. It also depends on the operation header (`vf_binop.h`) having emitted a kernel whose parameter ordering matches the `TEST_RUN` macro selected by the driver.

## Integration points
Drivers such as `vf_vfwadd-run-1-f16.c` and `vf_vfwadd-run-2-f16.c` include this header after configuring type aliases, operation symbols, and sometimes `SINGLE`. That makes this file the reusable runtime validator for widened RVV floating binary lowering, distinct from the fixture-table-based `vf_binop_run.h`.

## Risks
These checks use exact equality, so the test assumes the scalar reference expression and the generated vector code round identically after widening. The meaning of `TIN` changes when `SINGLE` is defined, and the expressions `LIMIT + i & 1964` and `LIMIT + i & 628` rely on C operator precedence to mean `(LIMIT + i) & mask`, which is correct but easy to misread.

## Test/build signals
This file has no direct `dg-*` lines. Its success condition is that the downstream `dg-do run` test completes with no failed `assert`, proving the widened kernel matched the exact scalar model across 512 lanes.
