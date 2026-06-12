# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-loop-4.c

## Purpose
Various tests for loops that aren't infinite, strictly speaking, but look bogus. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `test_wrong_way_signed_1`, `test_wrong_way_signed_2`, `test_wrong_way_signed_3`, `test_wrong_way_unsigned_1`, `test_wrong_way_unsigned_2`, `test_wrong_way_unsigned_3`, `test_1`
- Externally modeled APIs/calls: `maybe_useful_work`

## Control flow
- `test_wrong_way_signed_1` (lines 13-18): contains loop-driven path exploration.
- `test_wrong_way_signed_2` (lines 20-24): contains loop-driven path exploration.
- `test_wrong_way_signed_3` (lines 26-32): contains loop-driven path exploration.
- `test_wrong_way_unsigned_1` (lines 40-45): contains loop-driven path exploration.
- `test_wrong_way_unsigned_2` (lines 47-51): contains loop-driven path exploration.
- `test_wrong_way_unsigned_3` (lines 53-59): contains loop-driven path exploration.
- `test_1` (lines 63-71): contains loop-driven path exploration.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- The file is mainly a compile-time smoke/regression case with no explicit warning annotations.
