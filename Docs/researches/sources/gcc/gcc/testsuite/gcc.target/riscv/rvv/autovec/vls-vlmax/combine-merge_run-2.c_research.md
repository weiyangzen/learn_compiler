# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/combine-merge_run-2.c

## Purpose
Runtime validation for the companion combine/merge compile test. It confirms that the vector literal built by the included source file places one scalar in the first five lanes and the other scalar in the remainder.

## Important APIs/Data Structures
The file includes `combine-merge-2.c` directly, reuses that file's vector typedef and constructor function, and verifies output with `__builtin_abort`.

## Control Flow
`main` seeds two scalar values, allocates an output array sized from the included vector typedef, calls the constructor, and checks the first five lanes against the first scalar and all later lanes against the second.

## Dependencies
Headers/includes: `combine-merge-2.c`. Key test options: `-mrvv-vector-bits=zvl -O3`.

## Integration Points
This is the run-time counterpart to the compile-only combine/merge pattern test. By including the companion C file directly, it ensures the exact same implementation underlies both codegen and correctness coverage.

## Risks
Direct inclusion keeps the implementation synchronized but also means any change in the companion file immediately affects this run harness. The check is strict lane-by-lane equality, which is appropriate because the source literals are exact scalars.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-mrvv-vector-bits=zvl -O3`. Scan/build signals: No explicit dg-final scan appears in the file.
