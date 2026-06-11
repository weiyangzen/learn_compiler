# Research: sources/binutils-gdb/libdecnumber/bid/decimal32.c

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/decimal32.c`
Purpose: BID-flavored `decimal32` API wrapper mirroring the `decimal128` pattern for 32-bit decimal floating point.

Important symbols/configuration:
- Includes `dpd/decimal32.c` under temporary macro-renamed entry points like `__dpd32FromNumber`.
- Implements `decimal32FromNumber`, `decimal32ToNumber`, `decimal32ToString`, `decimal32ToEngString`, `decimal32FromString`.
- `IN_LIBGCC2` changes exported names to `__decimal32*`.
- Uses `_dpd_to_bid32`, `_bid_to_dpd32`, `__host_to_ieee_32`, `__ieee_to_host_32`.

Dependencies:
- `bid-dpd.h`, DPD implementation, and decNumber/decContext APIs.

Integration role:
- Converts between generic `decNumber` and BID-encoded `decimal32` values used by runtime code.

Risks:
- Same endian/representation sensitivity as `decimal128.c`, though simpler because 32-bit host/IEEE copies are direct.
- Conversion correctness depends on `_Decimal32` layout matching runtime expectations.

Study notes:
- Structure is intentionally template-like across 32/64/128; differences are mostly helper names and context initializer (`DEC_INIT_DECIMAL32`).
