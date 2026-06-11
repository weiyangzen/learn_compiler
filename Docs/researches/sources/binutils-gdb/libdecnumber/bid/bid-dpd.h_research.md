# Research: sources/binutils-gdb/libdecnumber/bid/bid-dpd.h

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libdecnumber/bid/bid-dpd.h`
- ABI header for decimal BID<->DPD conversion helpers, defining local integer types, a 128-bit struct, and `_Decimal32/_64/_128` aliases when not building inside `libgcc2`.
- Declares six conversion functions (`_bid_to_dpd*`, `_dpd_to_bid*`). This is binary-tooling relevant because it fixes parameter types and the 128-bit in-memory representation used by the conversion code.
