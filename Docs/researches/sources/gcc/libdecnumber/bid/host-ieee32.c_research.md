# Research: sources/gcc/libdecnumber/bid/host-ieee32.c

## Purpose
This file defines bridge helpers between the host `_Decimal32` type and the library `decimal32` storage form. In the listed implementation, the bridge is a raw byte copy because no word swapping is required.

## Important APIs/Data Structures
The public functions are `__host_to_ieee_32` and `__ieee_to_host_32`. The file includes `<string.h>`, `bid-dpd.h`, and `decimal32.h`. No additional structures are introduced beyond the source and destination decimal types.

## Control Flow
Both functions perform a four-byte `memcpy` from input to output. There is no conditional logic, special-case handling, or encoding conversion in this file; it exists solely to normalize representation access for callers.

## Dependencies
The implementation depends on `memcpy` from the C library and on the type declarations visible through the included headers. It also depends on the broader design assumption that a simple byte copy is sufficient for 32-bit decimal values on supported hosts.

## Integration Points
`decimal32.c` uses these helpers before and after calling `_dpd_to_bid32` and `_bid_to_dpd32`. `Makefile.in` builds this file as a separate object, so it is a formal part of the BID decimal32 conversion path rather than an inline utility.

## Risks
The file assumes host and IEEE storage differ only in type identity, not byte order or padding. If a platform used a nontrivial `_Decimal32` ABI, these functions would be too weak to adapt it. The lack of branching or validation means any incompatibility would surface only as downstream conversion errors.

## Test/Build Signals
`Makefile.in` has an explicit build rule for `host-ieee32.o`. There are no file-local tests; the bridge is validated indirectly by successful decimal32 conversion and formatting paths that rely on it.
