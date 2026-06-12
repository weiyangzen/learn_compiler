# Research: sources/gcc/libgcc/config/frv/cmovd.c

## Purpose
This file implements `__cmovd`, an overlap-safe move routine optimized around 8-byte chunks for FR-V runtimes.

## Important APIs/Data Structures
- Exports `void __cmovd (long long *dest, const long long *src, unsigned len)`.
- Uses byte pointers in addition to `long long *` views.

## Control Flow
- If the destination does not overlap the source in a harmful way, it copies forward in 8-byte chunks and then copies any byte tail.
- Otherwise it copies backward byte-by-byte, preserving `memmove`-style semantics.

## Dependencies
- None beyond standard C pointer arithmetic and layout assumptions.

## Integration Points
- Can be called by ABI code expecting an FR-V doubleword move helper.
- Related in purpose to `cmovh.c`, `cmovw.c`, and the assembly-visible `__cmov` wrapper in `frv/lib1funcs.S`.

## Risks
- Overlap detection is explicit and must remain correct; off-by-one mistakes would corrupt overlapping copies.

## Test/Build Signals
- Good tests are forward/backward overlap cases and non-multiple-of-8 lengths.
