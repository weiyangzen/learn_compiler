# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-105.c

## Purpose
Debug-info and control-flow regression for `returns_twice` calls with `_BitInt(129)` arguments and computed gotos.

## Important APIs/Data Structures
External `foo(int)` and `bar(_BitInt(129))`, functions `baz` and `qux`, label arrays `q[]`, and `goto *q[x & 1];` in `baz`.

## Control Flow
`baz` jumps into a label sequence, calls `foo(foo(3))`, calls `bar(y)`, and dispatches indirectly. `qux` uses the same labels without the backedge. The structure stresses edge placement in optimized debug builds.

## Dependencies
Requires `-O2 -g` and `__BITINT_MAXWIDTH__ >= 129`.

## Integration Points
Exercises CFG construction, debug location tracking, indirect goto handling, and wide argument passing to a `returns_twice` callee.

## Risks
Debug builds can expose issues hidden in plain optimized builds, especially around labels and nonlocal control-flow semantics.

## Test/Build Signals
Compile-only signal with emphasis on not crashing or miscompiling under `-g`.
