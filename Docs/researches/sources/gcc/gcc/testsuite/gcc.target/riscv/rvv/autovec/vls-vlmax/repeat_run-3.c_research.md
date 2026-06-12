# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat_run-3.c

## Purpose
This runtime harness validates the eight-byte repeating motif emitted by `repeat-3.c`. It checks that the output repeats `a` through `h` with period 8.

## Important APIs/Data Structures
It includes `repeat-3.c`, which provides `vnx16qi`, `vnx32qi`, `vnx64qi`, `vnx128qi`, and the matching helper functions. Results are inspected via plain `int8_t` arrays.

## Control Flow
`main` initializes eight scalars, runs each helper, and checks each lane according to `i % 8`. The check is written as a flat `if/else if` chain that aborts on the first mismatch.

## Dependencies
Dependencies are `repeat-3.c`, GCC vector memory layout, and RVV runtime execution. The file is built with `-mrvv-vector-bits=zvl -O3`.

## Integration Points
This file gives runtime confirmation for the RV64-specific eight-scalar repetition compile test. It ensures that larger scalar-pack patterns still materialize in the right lane order.

## Risks
The check logic is long and repetitive, so maintenance mistakes are possible if the pattern changes. It remains byte-vector-specific.

## Test/Build Signals
The test passes when all four helper outputs repeat the eight-scalar sequence exactly. Any lane mismatch aborts the run.
