# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/struct_vect_run-14.c

## Purpose
This runtime file checks the direct accumulation variant where `dest[i]` is incremented by the first field of an interleaved record with stride 3.

## Important APIs/Data Structures
It includes the matching compile source and redefines `TEST_LOOP` as a per-type runtime harness. The harness allocates `out` and `in` arrays and, for runtime-count variants, iterates the trip-count set `{0, 1, N - 1}` to cover empty, singleton, and long tails.

## Control Flow
The harness initializes a preexisting destination progression and an interleaved source progression, calls the generated function, and checks that each element is either unchanged or incremented by `in[i * stride]` depending on whether the loop executed that lane.

## Dependencies
Its local dependency is `struct_vect-14.c`. The runtime-count variants also introduce a local `N` override when the compile source itself takes `n` as a parameter.

## Integration Points
These files are the runtime counterparts to `struct_vect-13.c` through `struct_vect-18.c`. They cover the simpler “single extracted field added into destination” shape rather than the full `f2`…`g8` family.

## Risks
The fixed-count and runtime-count pairs cover slightly different surfaces, so a bug can appear in only one half of the pair. The runtime-count cases are also sensitive to off-by-one tail handling because they explicitly test `0`, `1`, and `N-1`.

## Test/Build Signals
The main signals are `dg-do run { target { riscv_v`, `-mrvv-vector-bits=scalable -fno-vect-cost-model`.
