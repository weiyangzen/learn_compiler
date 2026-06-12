# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/series-2.c

## Purpose
This file tests descending arithmetic series generation: each instantiation uses step `-1` and a width-dependent starting value such as `1`, `3`, `7`, or `2047`. The intent is to ensure GCC still bases the construction on RVV index generation rather than CSR-mediated scalar setup.

## Important APIs/Data Structures
- `DEF_SERIES(...)` appears 30 times across the same width/type matrix as `series-1.c`.
- The `int16_t` names track the starting value accurately (`b1sm1n2`, `b3sm1n4`, ...), while the `int32_t` and `int64_t` suffixes collapse to `b0sm1...` despite nonzero bases, so the suffix should be read as a mnemonic label rather than a full semantic source of truth.
- The final directives still require `vid.v` and forbid `csrr`.

## Control Flow
The file contributes generated straight-line routines only; there is no handwritten branching or iteration. The DejaGnu harness compiles the instantiated functions and evaluates only backend code shape.

## Dependencies
It depends on `def.h`, RVV-enabled compilation, disabled instruction scheduling, and `-fno-builtin`. Those options make the assembler pattern stable enough for exact counts.

## Integration Points
The main integration point is GCC's transformation from an affine descending sequence into RVV operations. The file checks that even nontrivial bases and negative steps still route through the vector index machinery.

## Risks
The mismatch between some symbol suffixes and actual bases is a maintainability risk when reading failures. The scan is also brittle against valid instruction-selection changes or refactoring in how affine vector series are expressed.

## Test/Build Signals
The required signals are exactly 30 `vid.v` instructions and no `csrr`. There is no runtime validation of the produced sequence values in this source subset.
