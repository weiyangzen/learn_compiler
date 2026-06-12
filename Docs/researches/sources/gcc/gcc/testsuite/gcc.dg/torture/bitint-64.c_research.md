# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-64.c

## Purpose
This PR `middle-end/114332` test verifies atomic arithmetic on `_BitInt(5)` under `-fwrapv`. Adding enum value `22` to an atomic 5-bit signed integer initialized to zero should wrap to `-10`.

## Important APIs/Data Structures
The key data item is local `_Atomic _BitInt(5) b` inside `foo()`. Global `enum E { E22 = 22 } e = E22;` supplies the addend.

## Control Flow
`foo()` initializes the atomic to zero, performs `b += e`, and returns `b`. `main` calls `foo()` and aborts unless the result is `-10`.

## Dependencies
The test requires the effective target `sync_char_short`, uses `-std=c23 -fwrapv`, and depends on atomic lowering for small `_BitInt` types.

## Integration Points
This targets middle-end and backend handling of atomic read-modify-write on nonstandard integer widths, including the required two’s-complement wrap behavior under `-fwrapv`.

## Risks
Incorrect widening of the atomic operand or missing wrap semantics would produce `22`, `6`, or another truncated value instead of `-10`.

## Test/Build Signals
Success signal: `foo()` returns `-10`. Build signal: the DejaGnu target requirement screens out platforms without the needed atomic primitives.
