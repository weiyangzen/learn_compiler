# Research: sources/binutils-gdb/libdecnumber/bid/decimal32.h

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/decimal32.h`
Purpose: BID `decimal32` public header shim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal32.h"`.

Dependencies:
- DPD declarations.

Integration role:
- Exposes the shared `decimal32` interface independent of storage encoding backend.

Risks:
- No BID-specific declarations live here.

Study notes:
- Mirrors `decimal128.h` and `decimal64.h`.
