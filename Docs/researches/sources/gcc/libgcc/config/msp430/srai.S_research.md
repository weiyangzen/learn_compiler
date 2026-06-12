# Research: sources/gcc/libgcc/config/msp430/srai.S

## Purpose
This assembly file provides MSP430 ABI helpers for arithmetic right shift across several operand widths. It complements the C shift helpers with specialized entry points and small unrolled sequences for common call patterns.

## Important APIs/Data Structures
Important exported symbols include __mspabi_srai, __gnu_mspabi_srap, __mspabi_sral, __mspabi_srall. The file defines both fixed-count entry points like `__mspabi_*_n` and counted-loop variants for 16-bit, 32-bit, and 64-bit data paths.

## Control Flow
The fixed-count entry points are laid out as fall-through chains so one entry can reuse the next sequence of single-bit shifts. The generic helpers loop on the shift count register, and the 64-bit variant repacks arguments into the ABI-mandated result registers before iterating across four words.

## Dependencies
The code depends on MSP430 register calling conventions and the distinction between classic `RET` and large-model `RETA`.

## Integration Points
Generated code can call these ABI-named helpers for shifts that are awkward to inline on a 16-bit architecture, especially when the shift amount is not a compile-time constant.

## Risks
These routines are compact because of fall-through structure and register reuse, which also makes them fragile. A wrong entry ordering or carry/rotate step would affect many helper names at once.

## Test/Build Signals
The first build signal is that the file contributes cleanly to the MSP430 libgcc or runtime archive. Useful runtime checks target ABI entry points, multiword arithmetic edge cases, and small-memory ABI differences between classic MSP430 and MSP430X large code models.
