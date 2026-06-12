# Research: sources/gcc/gcc/m2/mc-boot/GStrLib.h

## Purpose
`GStrLib.h` declares the fundamental bounded-string manipulation routines implemented in `GStrLib.cc`.

## Important APIs/Data Structures
The public API covers concatenation, lexicographic comparison, equality, length, copying, substring checks, and leading-whitespace trimming. No additional structs are introduced.

## Control Flow
There is no executable logic here, but the API clearly targets fixed-size Modula-2-style character arrays rather than heap-managed strings.

## Dependencies
The header only requires the generated runtime preamble.

## Integration Points
Many other runtime modules include this header, making it a foundational utility contract across the `mc-boot` subset.

## Risks
The interface uses raw pointers and explicit `_high` bounds, so callers must provide correctly terminated buffers and consistent bounds. Semantics such as truncation and whitespace definition are not visible from the declarations alone.

## Test/Build Signals
This is a simple declaration header. The main build signal is consistency with `GStrLib.cc`, while runtime tests need to cover the various bounded-string edge cases.
