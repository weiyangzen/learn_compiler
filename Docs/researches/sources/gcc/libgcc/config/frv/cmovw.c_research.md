# Research: sources/gcc/libgcc/config/frv/cmovw.c

## Purpose
This file implements `__cmovw`, an overlap-safe move routine optimized around 4-byte chunks.

## Important APIs/Data Structures
- Exports `void __cmovw (int *dest, const int *src, unsigned len)`.

## Control Flow
- Copies forward in 4-byte words plus a byte tail when overlap is safe.
- Uses backward byte copying when source and destination overlap in the unsafe direction.

## Dependencies
- Pure C implementation with no external headers.

## Integration Points
- Complements `cmovd.c` and `cmovh.c` for different chunk widths and pairs with the assembly ABI glue in `frv/lib1funcs.S`.

## Risks
- Same overlap/copy-direction risks as the related move helpers.

## Test/Build Signals
- Useful tests include partial-word tails and self-overlap ranges.
