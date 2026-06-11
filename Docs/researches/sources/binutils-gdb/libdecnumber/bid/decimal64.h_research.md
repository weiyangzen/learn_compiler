# Research: sources/binutils-gdb/libdecnumber/bid/decimal64.h

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/decimal64.h`
Purpose: BID `decimal64` public header shim.

Important symbols/configuration:
- Single include: `#include "dpd/decimal64.h"`.

Dependencies:
- DPD public declarations.

Integration role:
- Shared API surface for DPD and BID backends.

Risks:
- No local specialization.

Study notes:
- Part of the minimal-wrapper header set.
