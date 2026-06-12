# Research: sources/gcc/gcc/testsuite/gcc.dg/vrp-min-max-2.c

## Purpose
This test verifies that a min/max clamping pair survives optimization because it is still needed before a left shift that would otherwise overflow the constrained range reasoning.

## Important APIs/data structures
- `Foo(int X)` clamps `X` into `[0, 191]` using two `if` statements, then returns `X << 23`.
- The comment states the min/max pair should survive.
- The dump scan expects one `MIN_EXPR` and one `MAX_EXPR` in `vrp2`.

## Control flow
- Conditional assignment for lower bound.
- Conditional assignment for upper bound.
- Final shifted return.

## Dependencies
- Depends on `-O2 -fdump-tree-vrp2` and `int32plus` target support.

## Integration points
- Covers a case where VRP must preserve range-clamping operations instead of optimizing them away.

## Risks
- Dump-shape sensitive.
- Narrow to one shift-based use case.

## Test/build signals
- `dg-do compile`.
- `dg-options "-O2 -fdump-tree-vrp2"`.
- `dg-require-effective-target int32plus`.
- Final scans require both `MIN_EXPR` and `MAX_EXPR` in the `vrp2` dump.
