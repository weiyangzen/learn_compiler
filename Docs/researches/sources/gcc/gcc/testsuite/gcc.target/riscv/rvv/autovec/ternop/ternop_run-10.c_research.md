# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/ternop/ternop_run-10.c

## Purpose
This runtime file validates ternary-op variant 10, whose core scalar semantic is that it computes `dst[i] = -(a[i] * b[i]) - dst[i]`, the floating-point negative fused multiply-add/sub form.

## Important APIs/Data Structures
It includes `ternop-10.c` and defines `TEST_LOOP` as a stack-array harness around `ternop_<TYPE>`. The concrete type coverage here is `TYPE`, `float`, `double`, and the trip-count coverage is `NUM`, `7`, `16`, `77`, `128`, `795`.

## Control Flow
For each type and size, the harness initializes several arrays with deterministic formulas, calls the tested vectorized function, and recomputes the expected scalar result lane by lane before aborting on the first mismatch.

## Dependencies
Its local dependency is `ternop-10.c`. The file depends on the `riscv_v` run target and scalable RVV options; full-width variants also use `-ffast-math` to match the fused compile tests.

## Integration Points
This file is the semantic oracle for the corresponding compile-only `ternop-*.c` test. The `ternop_nofm_run-*` wrappers then include this same file to reuse the runtime oracle under non-fused codegen settings.

## Risks
The very large trip counts in some variants intentionally stress tail handling and repeated vector loop execution. Variants that update one destination and then feed it into later lanes are also sensitive to dependency ordering mistakes in either the source template or the backend.

## Test/Build Signals
Key signals are `dg-do run { target { riscv_v`, `-mrvv-vector-bits=scalable -ffast-math`.
