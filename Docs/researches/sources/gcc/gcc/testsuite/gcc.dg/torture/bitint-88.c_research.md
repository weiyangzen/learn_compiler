# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-88.c

## Purpose
This PR `middle-end/123635` file mirrors `bitint-86.c` but swaps signed and unsigned destination roles: 513-bit arithmetic results are stored into unsigned globals first, then widened into signed and unsigned 1025-bit globals. It checks representation after both same-width and widened stores.

## Important APIs/Data Structures
Globals `a` through `h` are 513-bit values with mixed signedness opposite to `bitint-86.c`, and `i` through `p` are 1025-bit values. Helpers `f1` and `f2` perform the same `+` and `-` operations as in `bitint-86.c`, with `BEXTC` after each store.

## Control Flow
`main` follows the same poisoned-memory pattern as `bitint-86.c`: initialize globals with `memset`, call `f1`, repopulate the widened globals with poison, and call `f2` on the same operand set.

## Dependencies
The file depends on `bitintext.h`, large `_BitInt` arithmetic, and correct signedness conversion when storing arithmetic results into differently signed destinations.

## Integration Points
Together with `bitint-86.c`, this broadens the matrix of same-width versus widened results and signed versus unsigned destinations under the shared extraction harness.

## Risks
The highest-risk area is sign reinterpretation when storing results into differently signed globals of the same width and then into 1025-bit widened globals. Poisoned initialization also catches partial-store bugs.

## Test/Build Signals
Success signal: all `BEXTC` checks in both helpers pass. Build signal: the entire file is gated behind `__BITINT_MAXWIDTH__ >= 1025`.
