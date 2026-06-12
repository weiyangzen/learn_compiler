# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-41.c

## Purpose
- Tests `__builtin_sub_overflow` on `_BitInt(256)` using subtraction from zero.
- Verifies both the boolean overflow result and the stored arithmetic result through the out-pointer.

## Important APIs/Data Structures
- `test256(_BitInt(256) *q)`
- `q[0]` is the input operand, `q[1]` receives the builtin result, and `q[2]` stores the expected value.
- `main` holds three three-element test blocks.

## Control Flow
- `test256` calls `__builtin_sub_overflow((_BitInt(256)) 0, q[0], q + 1)` and returns the overflow flag.
- `main` iterates over three cases and checks both the returned flag and the written result slot.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 256`
- `noipa`
- GCC builtin overflow support

## Integration Points
- Focused runtime coverage for builtin overflow lowering on very wide signed subtraction.
- Especially relevant to negation of ordinary values versus the signed minimum.

## Risks
- The signed minimum case should overflow when negated; mishandling that edge is common.
- The builtin has two outputs, so GCC must keep the flag and stored result coherent.

## Test/Build Signals
- `dg-do run` for `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive optimized and LTO runs may be skipped.
