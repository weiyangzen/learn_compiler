# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-84.c

## Purpose
This is a simplified `bitint-64.c` variant that routes the final value through the `bitintext.h` observation harness instead of a hard-coded equality test. It still exercises atomic addition on `_BitInt(5)` with enum value `22`.

## Important APIs/Data Structures
Global `enum E : char { E22 = 22 } e = E22;` is the addend. `main` creates local `_Atomic _BitInt(5) b = 0`, performs `b += e`, and passes `b` to `BEXTC` after including `../bitintext.h`.

## Control Flow
There is no separate helper. `main` performs the atomic update and then relies on `BEXTC(b)` to validate the resulting representation/value.

## Dependencies
The source depends on `bitintext.h`, the `sync_char_short` effective target, and atomic support for small `_BitInt` values. It is compiled as C23 with pedantic errors.

## Integration Points
This source connects the atomic `_BitInt` arithmetic path with the shared extraction harness, giving coverage both for value computation and for observing the result in the harness-specific way.

## Risks
The same wraparound risks as `bitint-64.c` apply, with the added risk that the harness may expose storage-layout bugs even if the computed numeric value is correct.

## Test/Build Signals
Success signal: `BEXTC(b)` passes and execution returns `0`. Build signal: DejaGnu target gating ensures the necessary atomic support exists.
