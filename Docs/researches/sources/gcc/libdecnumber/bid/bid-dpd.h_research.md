# Research: sources/gcc/libdecnumber/bid/bid-dpd.h

## Purpose
This header defines the minimal type and function interface for converting decimal floating-point values between BID and DPD encodings for 32-, 64-, and 128-bit formats.

## Important APIs/Data Structures
The core types are `UINT32`, `UINT64`, and `UINT128` with `UINT128` represented as two `UINT64` words. Outside `IN_LIBGCC2`, the header aliases `_Decimal32`, `_Decimal64`, and `_Decimal128` onto those storage types. The exposed APIs are `_bid_to_dpd32`, `_dpd_to_bid32`, `_bid_to_dpd64`, `_dpd_to_bid64`, `_bid_to_dpd128`, and `_dpd_to_bid128`.

## Control Flow
There is no executable flow in the header. Its logical flow is: define storage types, optionally provide `_Decimal*` aliases for non-libgcc builds, then declare the six conversion entry points used by the wrapper and host-bridge code.

## Dependencies
The file is self-contained in the listed form and does not include other headers. It relies on the `IN_LIBGCC2` macro to decide whether the `_Decimal*` names are actual language types from the compiler or local storage aliases.

## Integration Points
This header is the common interface between `bid2dpd_dpd2bid.c`, the `decimal32/64/128.c` wrappers, and the `host-ieee*.c` bridge implementations. It also defines the word layout assumptions consumed by the large lookup-table header `bid2dpd_dpd2bid.h`.

## Risks
The `_Decimal128` alias maps to a two-word struct when `IN_LIBGCC2` is not defined, so code that assumes the native compiler `_Decimal128` ABI would be wrong in that mode. The 128-bit representation is word-based rather than opaque, which makes endianness and word-order assumptions visible across the conversion layer.

## Test/Build Signals
`Makefile.in` compiles both `bid2dpd_dpd2bid.c` and the host bridge files against this header, so breakage here would surface quickly at compile time. The header is small but central: any signature drift would propagate into all BID wrapper objects.
