# Research: sources/gcc/gcc/testsuite/gcc.dg/vrp-min-max-1.c

## Purpose
This compile-only optimizer test checks that classic VRP can infer range relationships and eliminate explicit ternary min/max forms before the `mergephi2` dump, where they should reappear as `MIN_EXPR` and `MAX_EXPR`.

## Important APIs/data structures
- `foo1` returns `x < y ? x : y` after constraining `y >= 10` and `x <= 9`.
- `foo2` returns `x > y ? x : y` under the same guards.
- `bar()` is an external sink used on out-of-range paths.
- Dump scans look for `MIN_EXPR`/`MAX_EXPR` in `mergephi2` and their absence in `vrp1`.

## Control flow
- Each function has two guard returns to `bar()`.
- The remaining path computes a conditional min or max.
- The test relies on optimizer dumps, not runtime behavior.

## Dependencies
- Depends on VRP and dump pipeline configuration from `-fdump-tree-vrp1 -fdump-tree-mergephi2 -fdisable-tree-evrp`.

## Integration points
- Targets range reasoning strong enough to normalize explicit comparisons into internal min/max expressions.

## Risks
- Sensitive to pass ordering and dump naming.
- It checks expression presence/absence, not exact CFG shape.

## Test/build signals
- `dg-do compile`.
- `dg-options "-O2 -fdump-tree-vrp1 -fdisable-tree-evrp -fdump-tree-mergephi2"`.
- Final scans require one `MIN_EXPR` and one `MAX_EXPR` in `mergephi2`, and none in `vrp1`.
