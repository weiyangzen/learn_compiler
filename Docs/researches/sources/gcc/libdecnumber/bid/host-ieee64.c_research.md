# Research: sources/gcc/libdecnumber/bid/host-ieee64.c

## Purpose
This file provides the host-to-library representation bridge for 64-bit decimal values. Like the 32-bit bridge, it uses raw byte copying rather than active transformation.

## Important APIs/Data Structures
The key APIs are `__host_to_ieee_64` and `__ieee_to_host_64`. The file includes `<string.h>`, `bid-dpd.h`, and `decimal64.h`, and it introduces no additional state beyond the source and destination decimal types.

## Control Flow
Both functions execute an eight-byte `memcpy` from one representation object to the other. There is no endian branch, no special encoding logic, and no error handling in the implementation.

## Dependencies
The file depends on `memcpy` and on the surrounding type declarations from the BID headers. It also depends on the architectural assumption that `_Decimal64` and `decimal64` differ only by type name and can be safely bridged via byte copy.

## Integration Points
`decimal64.c` uses these functions to move values into and out of the host-endian form expected by `_dpd_to_bid64` and `_bid_to_dpd64`. `Makefile.in` compiles the file separately, making it part of the formal conversion pipeline for decimal64.

## Risks
If any supported platform requires byte swapping, padding adjustment, or different word layout for `_Decimal64`, this implementation would be insufficient. Because the function bodies are trivial and symmetric, mismatches would not be diagnosed locally and would instead appear as wrong decimal conversions downstream.

## Test/Build Signals
The explicit `Makefile.in` rule for `host-ieee64.o` confirms this is a first-class build artifact. Validation has to come indirectly from successful decimal64 round-trip and formatting behavior, since the file contains no assertions or tests.
