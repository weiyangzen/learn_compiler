# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/merge_run-6.c

## Purpose
This file is a runtime regression test for the smallest nontrivial merge cases provided by the unlisted `merge-6.c`. It confirms that alternating merge semantics remain correct for 4-byte and 2-byte element groupings plus half-precision vectors.

## Important APIs/Data Structures
It uses `vnx4qi`, `vnx4uqi`, `vnx2hi`, `vnx2uhi`, and `vnx2hf`, together with opaque functions `merge0`, `merge1`, `merge2`, `merge3`, and `merge6`. Each test case stores expected results in literal vectors and checks an output vector written by pointer.

## Control Flow
`main` executes a simple sequence: initialize inputs, call one merge helper, iterate over the result lanes, and abort on mismatch. The expected pattern always keeps even lanes from the first input and odd lanes from the second input.

## Dependencies
The implementation functions come from `merge-6.c`, which is not part of the listed subset. The file also relies on GCC vector extensions, `__builtin_abort`, and dejagnu options for RVV execution with fixed vector bits.

## Integration Points
Within the RVV autovec testsuite, this file provides semantic coverage for tiny vectors that can expose lowering differences from the larger merge tests. It integrates as a direct executable test rather than an assembly matcher.

## Risks
Only observed behavior is visible here, not the actual generated idiom inside `merge-6.c`. The file omits wider element types, so it should be interpreted as a width-focused edge-case driver rather than broad merge coverage.

## Test/Build Signals
The file is gated by `riscv_v` and runs with `-O3 -mrvv-vector-bits=zvl`. A pass means every lane in every tested vector exactly matches the expected merge pattern.
