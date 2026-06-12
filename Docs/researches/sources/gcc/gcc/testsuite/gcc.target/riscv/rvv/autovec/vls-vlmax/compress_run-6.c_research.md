# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/compress_run-6.c

## Purpose
Runtime verification for one of the compress-pattern shuffle tests. It includes the companion compile-time source and checks that every mask-selected lane is placed exactly where the constant shuffle mask dictates.

## Important APIs/Data Structures
The file reuses the vector typedefs and `test_<n>` workers from `assert.h`. Validation is pure lane-by-lane `assert` on explicit expected vectors.

## Control Flow
For each worker exposed by the included file, `main` constructs concrete input vectors, computes an expected result literal matching the shuffle mask, calls the worker, and then asserts equality across all lanes. Larger numbered variants simply repeat this structure for more vector widths and types.

## Dependencies
Headers/includes: `assert.h`, `compress-6.c`. Key test options: `-O3 -mrvv-vector-bits=zvl`.

## Integration Points
This file is the semantic backstop for the compile-only `compress-*.c` assembly scans. By including the companion C file directly, it validates exactly the same function bodies that the scan test compiled.

## Risks
The run harness hardcodes expected lane orderings, so it is precise but verbose. If the included companion changes vector typedef names or function numbering, this file must change in lockstep.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-O3 -mrvv-vector-bits=zvl`. Scan/build signals: No explicit dg-final scan appears in the file.
