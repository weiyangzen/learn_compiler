# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vf_binop_data.h

## Purpose
This header is the golden-data catalog for floating vector-scalar binary regression tests in the RVV `vx_vf` suite. It centralizes per-operation fixtures for `_Float16`, `float`, and `double` so the small driver files can instantiate one operation at a time without embedding their own constants.

## Important APIs/data structures
The public contract is `N=16`, `TEST_BINOP_DATA(T, NAME)`, and `TEST_BINOP_DATA_WRAP(T, NAME)`. Each exported object is a type-and-operation-specific array such as `test_float_add_data`; the declared shape is `[][4][N]`, while the run harness reads logical slices for the scalar operand, the vector input, and the expected result. Operations present in this file include `NAME`, `mul`, `add`, `sub`, `rdiv`, `rsub`, `min`, `max`.

## Control flow
There is no executable control flow here; the header is consumed purely through macro-selected globals. Driver files bind `T`, `NAME`, and `TEST_DATA`, then `vf_binop_run.h` walks these tables row by row, passing the scalar in `TEST_DATA[i][0][0]` to a generated kernel and comparing the generated vector against the expected slice.

## Dependencies
This file is self-contained C data with no includes. Its real dependencies are structural: consumers must agree on `N`, on the `TEST_BINOP_DATA_WRAP` naming convention, and on the convention that each test case row stores the scalar and expected vectors in fixed positions.

## Integration points
The integration path is `vf_*run-1-*.c` -> `vf_binop.h` function generator -> this data header -> `vf_binop_run.h` shared `main`. That makes this file the semantic oracle for RVV autovectorization tests covering vector-scalar add, sub, mul, div, reverse-sub/div, and min/max style patterns.

## Risks
The fixed second dimension of `4` is looser than the three slices consumed by `vf_binop_run.h`, so the logical layout is partly by convention rather than by type. The constants are dense hexadecimal floating literals, which makes accidental transcription errors hard to spot, and zero or tiny expected values can interact sharply with the relative-difference comparison in the shared run harness.

## Test/build signals
This header has no `dg-*` lines and does not build on its own. Its validation signal is indirect: downstream run tests pass only when these tables, the generated kernel, and the tolerance logic in `vf_binop_run.h` all agree.
