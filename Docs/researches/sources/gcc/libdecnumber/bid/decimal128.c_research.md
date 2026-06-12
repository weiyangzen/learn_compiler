# Research: sources/gcc/libdecnumber/bid/decimal128.c

## Purpose
This file adapts the shared DPD decimal128 implementation to expose a BID-backed `decimal128` API. It reuses the DPD implementation by textual inclusion, then wraps the conversion boundaries so callers see BID-encoded values.

## Important APIs/Data Structures
The exported functions are `decimal128FromString`, `decimal128ToString`, `decimal128ToEngString`, `decimal128FromNumber`, and `decimal128ToNumber`, with optional symbol renaming under `IN_LIBGCC2`. The key local data structure is the union containing `_Decimal128` and `decimal128`, used to reinterpret the same bits across the host decimal type and the library struct representation. The file also depends on `__host_to_ieee_128`, `__ieee_to_host_128`, `_dpd_to_bid128`, and `_bid_to_dpd128`.

## Control Flow
The file first remaps the common `decimal128*` names onto `__dpd128*`, includes `dpd/decimal128.c`, then undefines the remaps and defines BID-facing wrappers. `decimal128FromNumber` calls the DPD implementation, converts from the DPD big-endian representation into host order, runs `_dpd_to_bid128`, and converts back into the stored `decimal128` form. `decimal128ToNumber` performs the inverse path. String conversions route through `decimal128ToNumber` or `decNumberFromString` plus `decimal128FromNumber`, keeping formatting logic in `decNumber`.

## Dependencies
Direct dependencies visible in this file are the included `dpd/decimal128.c`, `bid-dpd.h`, and the host bridge functions declared in `host-ieee128.c`. It also uses `decContext`, `decNumber`, `decContextDefault`, `decNumberFromString`, `decNumberToString`, `decNumberToEngString`, and `decContextSetStatus` through declarations brought in by the included DPD implementation.

## Integration Points
This file is one of the selectable `decimal128` implementations referenced by `Makefile.in` through `$(enable_decimal_float)`. It bridges three representation domains: the shared DPD decimal implementation, the BID conversion core, and the host compiler's `_Decimal128` layout.

## Risks
The implementation relies on textual inclusion of another `.c` file, so symbol remapping and declaration visibility must stay exact. Endianness handling is delicate: comments note that the DPD path returns big-endian storage while `_dpd_to_bid128` expects host-endian word order. The union-based bit reinterpretation also assumes `_Decimal128` and `decimal128` are layout-compatible after byte-order adjustment.

## Test/Build Signals
`Makefile.in` has a dedicated rule for building `decimal128.o` from the directory selected by `enable_decimal_float`, and that rule explicitly depends on `decimal128Local.h` and `decimal128Symbols.h`. The file has no internal tests, but its wrapper logic is exercised whenever decimal128 string or `decNumber` conversion is built against the BID backend.
