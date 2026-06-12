# Research: sources/gcc/libdecnumber/bid/host-ieee128.c

## Purpose
This file provides byte-order bridge functions between the host compiler's `_Decimal128` representation and the library's `decimal128` storage representation expected by the BID/DPD conversion layer.

## Important APIs/Data Structures
The exported functions are `__host_to_ieee_128` and `__ieee_to_host_128`. The file includes `dconfig.h`, `bid-dpd.h`, and `decimal128.h`, and it relies on the `WORDS_BIGENDIAN` configuration macro to decide whether the two 64-bit halves of a 128-bit value must be swapped.

## Control Flow
Both functions are simple copy bridges. On little-endian builds they perform a straight 16-byte `memcpy`. On big-endian builds they copy the upper and lower eight-byte halves in swapped order because the downstream conversion code expects the 64-bit words of a decimal128 value in little-endian order.

## Dependencies
The file depends on `<string.h>` for `memcpy`, on `dconfig.h` for endianness configuration, and on the local decimal type headers for type names. The behavior is coupled to the word-order assumptions documented in the file comment and consumed by `_bid_to_dpd128` and `_dpd_to_bid128`.

## Integration Points
`decimal128.c` calls these bridge functions before and after invoking the core 128-bit BID/DPD conversion routines. `Makefile.in` builds this file as a dedicated object, making it a shared ABI adaptation layer for all decimal128 wrapper operations.

## Risks
This file encodes a critical assumption: the converter operates on 64-bit halves in little-endian order, not merely on raw bytes. If `WORDS_BIGENDIAN` is wrong or the host `_Decimal128` ABI differs from the assumed two-half layout, conversions will silently corrupt values. Because both functions are symmetric copies, such errors would not be caught internally.

## Test/Build Signals
`Makefile.in` has an explicit compile rule for this file. There are no direct tests, but decimal128 conversion correctness on big-endian hosts depends heavily on these two short functions, so round-trip and endian-specific tests would be the main validation mechanism.
