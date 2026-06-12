# Research: sources/gcc/libdecnumber/decPacked.h

## Purpose
This header declares the packed-decimal conversion API and the sign-nibble constants that define its wire representation.

## Important APIs/Data Structures
It defines default precision `DECPACKED_DefP`, the sign nibble macros `DECPPLUSALT`, `DECPMINUSALT`, `DECPPLUS`, `DECPMINUS`, `DECPPLUSALT2`, and `DECPUNSIGNED`, and the two public routines `decPackedFromNumber` and `decPackedToNumber`. There are no custom structs beyond reuse of `decNumber`.

## Control Flow
The header is declarative. Consumers include it to obtain the packed-decimal ABI, then call the two conversion routines with byte buffers, lengths, and scale storage.

## Dependencies
It sets `DECNUMDIGITS` if needed and includes `decNumber.h`, then `decPackedSymbols.h` for optional libgcc symbol remapping.

## Integration Points
`decPacked.c` implements the declared functions. Fixed-width decimal code can use this interface when data must be serialized as packed BCD instead of IEEE decimal encodings.

## Risks
The format contract depends on the caller understanding that the final nibble is a sign nibble and that scale lives out-of-band. Call sites that assume an inline exponent or unsigned trailing digit will misinterpret the buffer.

## Test/Build Signals
This header exposes no runtime guards, but the sign-nibble constants and default precision are the build-time signals that downstream code must match. `IN_LIBGCC2` remapping happens through the included symbols header.
