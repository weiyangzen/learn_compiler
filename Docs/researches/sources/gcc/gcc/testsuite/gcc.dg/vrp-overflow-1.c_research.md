# Research: sources/gcc/gcc/testsuite/gcc.dg/vrp-overflow-1.c

## Purpose
This runtime optimizer regression test checks that VRP does not combine incompatible dynamic ranges in a way that makes impossible comparisons look reachable and trigger `unreachable()`.

## Important APIs/data structures
- Eight functions `fle22`, `fle32`, `flt22`, `flt32`, `fgt22`, `fgt32`, `fge22`, and `fge32`.
- Each derives `unsigned i` and `unsigned j` from `a / 4` plus or minus a small constant.
- `unreachable()` is declared `noreturn` and marks the bad outcome if range reasoning goes wrong.

## Control flow
- Each function excludes one value of `j`, then returns early on a bound involving `i`.
- A final comparison such as `i <= j`, `i < j`, `i > j`, or `i >= j` should never hold on the remaining path.
- `main()` calls all eight functions with `argc`.

## Dependencies
- Depends on optimizer behavior under `-O2 -fno-tree-forwprop`.
- Uses `unreachable()` as the failure oracle.

## Integration points
- Targets subtle unsigned-range reasoning and overflow interactions inside VRP.

## Risks
- Because `main()` ignores return values, the only observable failure is an erroneous call to `unreachable()`.
- The test is dense and uses several closely related functions to pin down different comparison relations.

## Test/build signals
- `dg-do run`.
- `dg-options "-O2 -fno-tree-forwprop"`.
- Runtime pass if none of the functions reaches `unreachable()`.
