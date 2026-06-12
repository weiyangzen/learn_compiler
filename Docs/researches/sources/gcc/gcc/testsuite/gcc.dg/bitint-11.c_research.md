# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-11.c

## Purpose
Minimal regression test that comparing two `_BitInt(127)` values is accepted and the boolean result can be returned as `int` under optimization.

## Important APIs/Data Structures
Function `foo(_BitInt(127) x, _BitInt(127) y)` returns `x < y` directly.

## Control Flow
Single-expression return path with no locals or branches.

## Dependencies
Requires `-O2 -std=c23 -pedantic-errors` and the `bitint` target.

## Integration Points
Touches comparison semantics, truth-value formation, and conversion of a wide-integer comparison result to plain `int`.

## Risks
Although tiny, this is a good canary for regressions in compare expansion on nonstandard integer modes.

## Test/Build Signals
Compile-only signal; the file should optimize cleanly with no diagnostics.
