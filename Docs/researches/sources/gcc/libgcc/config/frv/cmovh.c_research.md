# Research: sources/gcc/libgcc/config/frv/cmovh.c

## Purpose
This file implements `__cmovh`, an overlap-safe move routine optimized around 2-byte chunks.

## Important APIs/Data Structures
- Exports `void __cmovh (short *dest, const short *src, unsigned len)`.

## Control Flow
- Uses forward copy in halfword units when overlap permits, then copies a final odd byte if needed.
- Falls back to backward byte copy when the regions overlap destructively.

## Dependencies
- None beyond standard C semantics.

## Integration Points
- FR-V runtime helper for halfword-oriented move operations.

## Risks
- Tail-byte handling is the main edge case.

## Test/Build Signals
- Validate with odd lengths and overlapping ranges.
