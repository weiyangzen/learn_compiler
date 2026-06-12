# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat_run-2.c

## Purpose
This runtime test validates the repeated four-byte motif from `repeat-2.c`. It checks that the output cycles through `a,b,c,d` for every supported vector size.

## Important APIs/Data Structures
The file includes `repeat-2.c`, reusing `vnx8qi` through `vnx128qi` and their helper functions. Output buffers are plain byte arrays sized from the vector types.

## Control Flow
`main` initializes four scalars, calls each helper, and iterates through the resulting array. The expected value is chosen by `i % 4`, with any mismatch causing `__builtin_abort`.

## Dependencies
It depends on `repeat-2.c`, GCC vector layout, and RVV run support with `-mrvv-vector-bits=zvl -O3`.

## Integration Points
This is the semantic half of the four-scalar repetition test pair. It ensures that the repeated-literal construction tested in `repeat-2.c` actually yields the intended periodic pattern in memory.

## Risks
Only byte vectors are covered, and only one specific 4-element periodicity is checked. The runtime test cannot distinguish between different correct lowering strategies.

## Test/Build Signals
The file passes when every output lane matches the expected `i % 4` selection among `a`, `b`, `c`, and `d`. Any mismatch aborts.
