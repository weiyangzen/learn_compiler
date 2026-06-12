# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_widen_wx_run.h
## Purpose
This header provides the shared `main` function for `wx`-form widening runtime tests in `autovec/vx_vf`. Its job is to interpret the selected `TEST_DATA` records, call the generated test kernel through `TEST_RUN`, and abort if any lane differs from the expected result.

## Important APIs/Data Structures
The runner expects the including source to define `WT`, `NT`, `NAME`, `TEST_DATA`, `DATA_TYPE`, and `TEST_RUN` before inclusion. Within each dataset record it loads `WT *vs2` (already widened source lanes), plus scalar `rs1`, `expect`, and mutable destination `vd`. `__builtin_abort` is the terminal failure API used when any checked lane mismatches the stored expectation.

## Control Flow
`main` loops over every element of `TEST_DATA` using `sizeof(TEST_DATA) / sizeof(TEST_DATA[0])` to determine the case count. For each record it extracts the operand pointers and scalar, invokes `TEST_RUN`, then performs a second inner loop over `N` elements to compare `vd[k]` with `expect[k]`. Any mismatch terminates the process immediately through `__builtin_abort`; otherwise `main` returns zero.

## Dependencies
The header depends entirely on preprocessor state established by the including wrapper source and on the matching dataset struct shape from `vx_widen_data.h`.

## Integration Points
This header is the executable part of the listed widening harness and is included textually by specific wrapper `.c` files such as `vx_vwaddu-run-1-u64.c` or `wx_vwsubu-run-1-u64.c`. Its field-access pattern must remain synchronized with the struct layouts emitted by `vx_widen_data.h` for the corresponding `{form}` case family.

## Risks
The runner assumes exact integer-style equality across lanes; if future widening tests use nontrivial floating-point tolerance requirements, this contract would be too strict. The only difference between the `wx` and sibling runner is the type of `vs2`, so copy-paste drift between them is a maintenance hazard. Because `main` is supplied by a header include, any accidental reuse in a different compilation unit would create multiple-definition conflicts.

## Test/Build Signals
This header has no own DejaGNU directives, but every including source is a `dg-do run` test whose pass condition is normal return from this `main`. Runtime aborts are the decisive correctness signal, while compile success confirms that the including wrapper provided a complete macro contract.
