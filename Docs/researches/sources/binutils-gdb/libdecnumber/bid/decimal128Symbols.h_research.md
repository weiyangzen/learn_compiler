# Research: sources/binutils-gdb/libdecnumber/bid/decimal128Symbols.h

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/decimal128Symbols.h`
Purpose: symbol-header shim for BID `decimal128`, forwarding to DPD symbol definitions.

Important symbols/configuration:
- Single include: `#include "dpd/decimal128Symbols.h"`.

Dependencies:
- DPD symbol remapping/export machinery.

Integration role:
- Keeps symbol naming/control unified across BID and DPD variants.

Risks:
- If BID ever needed different exported symbol policy, this forwarding header would be insufficient.

Study notes:
- This is part of the repository’s “same declarations, different encoding backend” pattern.
