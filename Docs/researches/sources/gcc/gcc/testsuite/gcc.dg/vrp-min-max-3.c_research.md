# Research: sources/gcc/gcc/testsuite/gcc.dg/vrp-min-max-3.c

## Purpose
This file is the EVRP analogue of `vrp-min-max-1.c`. It checks that early VRP eliminates explicit ternary min/max patterns before the later `fre1` dump materializes them as `MIN_EXPR` and `MAX_EXPR`.

## Important APIs/data structures
- `foo1` and `foo2` match the guarded min/max logic from `vrp-min-max-1.c`.
- Dump scans target `evrp` and `fre1` rather than `vrp1` and `mergephi2`.

## Control flow
- Two early exits to `bar()`.
- One remaining conditional min or max return in each function.

## Dependencies
- Depends on `-O2 -fdump-tree-evrp -fdump-tree-fre1`.

## Integration points
- Ensures the newer EVRP path performs the same normalization expected from classic VRP.

## Risks
- Highly tied to pass pipeline and internal expression naming.

## Test/build signals
- `dg-do compile`.
- Final scans require one `MIN_EXPR` and one `MAX_EXPR` in `fre1`, and neither in `evrp`.
