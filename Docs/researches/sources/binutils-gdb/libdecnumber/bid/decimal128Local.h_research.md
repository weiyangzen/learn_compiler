# Research: sources/binutils-gdb/libdecnumber/bid/decimal128Local.h

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/decimal128Local.h`
Purpose: local/private header shim for BID `decimal128`, forwarding to the DPD local header.

Important symbols/configuration:
- Single include: `#include "dpd/decimal128Local.h"`.

Dependencies:
- Whatever internal macros/types the DPD local header defines.

Integration role:
- Preserves directory-local include paths for BID code while reusing DPD internals.

Risks:
- BID-specific local behavior cannot be expressed here; this is purely an alias layer.

Study notes:
- Presence of a separate `Local` header suggests internal helpers/macros are split from public declarations upstream.
