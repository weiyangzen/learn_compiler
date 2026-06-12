# Research: sources/gcc/libgcc/config/gcn/lib2-bswapti2.c

## Purpose
This file implements `__bswapti2`, a 128-bit byte-swap helper for AMD GCN.

## Important APIs/Data Structures
- Includes `lib2-gcn.h` for `UTItype` and `UDItype`.
- Exports `UTItype __bswapti2 (UTItype x)`.

## Control Flow
- Splits the 128-bit input into low and high 64-bit halves.
- Byte-swaps each half manually with shifts and masks.
- Recombines the swapped former-low half as the new high half and the swapped former-high half as the new low half.

## Dependencies
- Depends on the target typedefs in `lib2-gcn.h`.

## Integration Points
- Provides a wide integer helper for codegen that needs 128-bit byte swapping on GCN.

## Risks
- Low complexity, though any typo in the manual byte assembly would be hard to spot without explicit tests.

## Test/Build Signals
- Straightforward 128-bit byte-swap test vectors are sufficient validation.
