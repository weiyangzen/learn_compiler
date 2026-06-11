# Research: sources/binutils-gdb/libdecnumber/bid/host-ieee128.c

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/host-ieee128.c`
Purpose: host/IEEE byte-layout conversion helpers for 128-bit decimal values, specifically handling host word endianness differences.

Important symbols/configuration:
- `__host_to_ieee_128`
- `__ieee_to_host_128`
- Conditional on `WORDS_BIGENDIAN` from `dconfig.h`.

Dependencies:
- `string.h` for `memcpy`.
- `dconfig.h`, `bid-dpd.h`, `decimal128.h`.

Integration role:
- Required by `decimal128.c` because BID/DPD conversion logic assumes the two 64-bit halves are in little-endian order.
- Acts as ABI glue between `_Decimal128` host representation and `decimal128` storage bytes.

Risks:
- The big-endian branch swaps only the two 64-bit halves, so correctness assumes per-half byte order is already suitable.
- Any mismatch between compiler `_Decimal128` layout and this assumption would break conversions.

Study notes:
- This file contains the clearest explicit documentation of the endian assumption behind the conversion layer.
