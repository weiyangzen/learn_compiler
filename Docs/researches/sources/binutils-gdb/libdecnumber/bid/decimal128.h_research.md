# Research: sources/binutils-gdb/libdecnumber/bid/decimal128.h

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/decimal128.h`
Purpose: BID-side header shim for `decimal128` that reuses the DPD declaration header verbatim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal128.h"`.

Dependencies:
- Entire API surface is inherited from the DPD header.

Integration role:
- Keeps BID and DPD frontends sharing the same type/function declarations while implementations diverge in `.c` files.

Risks:
- Any BID-specific declaration needs must be satisfied elsewhere; this file adds nothing locally.

Study notes:
- The BID/DPD distinction here is implementation-level, not interface-level.
