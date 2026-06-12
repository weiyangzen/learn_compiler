# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-46.c

## Purpose
- Regresses a tree-optimization issue involving right shifts of a signed `_BitInt(384)` value produced from an unsigned expression.
- Confirms the optimizer preserves the intended bit pattern for several shift counts.

## Important APIs/Data Structures
- `foo(int s)`
- Local `z = (-(unsigned _BitInt(384)) 4) >> s`
- `main` compares five exact expected literals.

## Control Flow
- `foo` builds a wide value by negating an unsigned 384-bit literal, then right-shifts it by the caller-supplied count and returns the result.
- `main` calls `foo` with several shift counts including `0`, `1`, `11`, `59`, and `123`.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 384`
- `noipa`

## Integration Points
- Narrow, optimizer-focused GCC runtime test for cast/shift interaction on wide integers.
- The file is tied directly to a tree-optimization PR and is meant to catch incorrect simplification.

## Risks
- The expression crosses signed/unsigned domains before shifting, so sign interpretation can be folded incorrectly.
- Large right shifts on multiword values are vulnerable to backend and middle-end mismatches.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive optimization and LTO runs may be skipped.
