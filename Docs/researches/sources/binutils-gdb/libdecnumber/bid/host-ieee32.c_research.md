# Research: sources/binutils-gdb/libdecnumber/bid/host-ieee32.c

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/host-ieee32.c`
Purpose: trivial host/IEEE copy helpers for 32-bit decimal values.

Important symbols/configuration:
- `__host_to_ieee_32`
- `__ieee_to_host_32`

Dependencies:
- `string.h`, `bid-dpd.h`, `decimal32.h`.

Integration role:
- Provides the same helper interface used by wrapper code, but for 32-bit values no endian shuffling is needed beyond raw byte copy.

Risks:
- Assumes `_Decimal32` and `decimal32` are layout-compatible at the byte level.

Study notes:
- The comments are broader than the implementation; the actual logic is just `memcpy` both ways.
